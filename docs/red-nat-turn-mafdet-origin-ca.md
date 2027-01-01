# Red: NAT de TURN y mafdet, Origin CA en el proxy público

Cambios **propuestos, no aplicados**. Nada de este documento se ejecutó en el router, en el proxy
ni en el .244; solo hubo consultas de lectura. Estado medido el 2027-01-01.

## 1. Estado real

| Punto | Estado | Fuente |
|---|---|---|
| NAT 3478 tcp/udp → .244:7178 (TURN) | Hecho. Regla `cuboip-qa-turn` | Barrido desde internet del 2026-10-27 (STUN binding responde); inventario del router del 2026-12-28 |
| NAT del relevo de TURN | **Incompleto.** Solo existe `cuboip-qa-turn-udp`, 7181/udp → .244:7181. coturn releva en 7180-7199/udp | Inventario del router del 2026-12-28; `min-port`/`max-port` de coturn en `despliegue-244.md` |
| NAT 3011-3013/tcp → .244:7151-7153 (mafdet) | Hecho. Reglas `cuboip-qa-sia`, `cuboip-qa-visonic`, `cuboip-qa-mlr2` | Mismo barrido e inventario |
| Origen de mafdet | **Abierto a todo internet.** Entre el 2026-11-20 y el 2026-12-19 el receptor guardó 3,404 tramas de escáneres como señales inválidas | Bitácora de mantenimiento, 2026-12-19 |
| Certificado del proxy | Autofirmado provisional, `CN=cubo.servicios360.com.mx`, **vencido el 2026-10-30** | `openssl s_client -connect 10.19.5.150:443 -servername cubo.servicios360.com.mx` |
| Modo SSL de Cloudflare | Full (no estricto): es el único que acepta un certificado de origen vencido por el 443. No se consultó el panel | Inferido del punto anterior |
| nginx del proxy | Igual a `proxy-publico/nginx/cuboip-publico.conf` de development salvo los nombres `.lan` (PR #6), que en el proxy siguen como IP | `diff` contra `/etc/nginx/conf.d/cuboip-publico.conf` |
| Protocolos TLS del proxy | `TLSv1 TLSv1.1 TLSv1.2 TLSv1.3` (valor de fábrica de `nginx.conf` en Ubuntu) | `nginx -T` |
| Log de acceso del proxy | Guarda el JWT de los hubs de SignalR: `/ari?access_token=...` queda completo en `cuboip-access.log` | Últimas líneas del log |

El .244 no respondía (ping, 22, 7101, 7143) al hacer esta revisión, así que lo que toca a ese equipo
(coturn, reglas de firewall) no se pudo comprobar en vivo.

## 2. Relevo de TURN (router)

coturn asigna a cada sesión un puerto de relevo dentro de `min-port=7180` y `max-port=7199`. Con
solo el 7181 abierto, una sesión por datos móviles conecta únicamente si le toca ese puerto.

Cambio en el router Ruijie EG310GH-P-E (10.19.5.1), Avanzado → Mapeo de puertos, regla
`cuboip-qa-turn-udp`:

| Campo | Hoy | Propuesto |
|---|---|---|
| Protocolo | UDP | UDP |
| Puerto externo | 7181 | 7180-7199 |
| IP interna | 10.19.5.244 | 10.19.5.244 |
| Puerto interno | 7181 | 7180-7199 |

Al guardar, revisar que el puerto interno quedó igual al externo: el 2026-12-28 el router
reescribió el puerto interno de otra regla de rango al cambiarle el nombre.

Comprobación, desde un equipo fuera de la red y con el .244 encendido:

```sh
# Credencial efímera de amon (api/Thot) y prueba de relevo con el cliente de coturn
turnutils_uclient -u <usuario_efimero> -w <credencial_efimera> -p 3478 -y 186.96.163.115
```

Debe terminar sin pérdida en varias corridas seguidas (cada una toma un puerto distinto del rango).

Si el equipo de red no quiere abrir 20 puertos, la alternativa es dejar la regla como está y
reducir coturn a un solo puerto (`min-port=7181`, `max-port=7181`), con lo que solo cabe una
sesión de video por datos móviles a la vez.

## 3. mafdet: limitar el origen

El router no limita por IP de origen, así que el filtro va en el .244. amon publica 7151-7153 con
Docker, y el tráfico a puertos publicados no pasa por `ufw`; la cadena que sí lo ve es
`DOCKER-USER`. El router conserva la IP de origen (wadjet registra las IP públicas de los equipos).

**Falta un dato que no está en el repo ni en las bitácoras: las IP públicas de las centrales de
alarma.** Sin ellas la regla no se puede aplicar.

```sh
# 1. Conjunto con los orígenes permitidos (la LAN y las centrales)
sudo apt-get install -y ipset ipset-persistent iptables-persistent
sudo ipset create mafdet-centrales hash:net -exist
sudo ipset add mafdet-centrales 10.19.0.0/16 -exist
sudo ipset add mafdet-centrales <IP_CENTRAL_1> -exist      # una línea por central

# 2. Todo lo demás que llegue a 7151-7153 se descarta antes de entrar al contenedor
sudo iptables -I DOCKER-USER -p tcp -m conntrack --ctdir ORIGINAL --ctorigdstport 7151:7153 \
     -m set ! --match-set mafdet-centrales src -j DROP

# 3. Persistencia
sudo netfilter-persistent save
```

Comprobación: desde una IP que no esté en el conjunto, `nc -vz 186.96.163.115 3011` debe agotar el
tiempo; desde la LAN, `nc -vz 10.19.5.244 7151` debe conectar; y el contador de la regla
(`sudo iptables -L DOCKER-USER -v -n`) debe subir con los intentos descartados.

Reversa: `sudo iptables -D DOCKER-USER ...` con los mismos argumentos y `sudo netfilter-persistent save`.

Antes de aplicar, confirmar en el .244 que amon sigue en red de puente (`docker inspect cuboip-amon
--format '{{.HostConfig.NetworkMode}}'`). Si estuviera en red del host, la regla va en `INPUT` con
`--dport 7151:7153` en lugar de `DOCKER-USER`. Esta regla no se probó: el .244 estaba apagado.

El .29 (FONZ) tiene la misma exposición en 8211-8213 → 7151-7153 y admite la misma regla.

## 4. Origin CA en el proxy (10.19.5.150)

El nginx ya lee `/etc/nginx/tls/origin.crt` y `origin.key`; lo que cambia es el contenido de esos
dos archivos y el modo SSL de Cloudflare.

1. Cloudflare → SSL/TLS → Origin Server → Create Certificate: RSA 2048, nombres
   `cubo.servicios360.com.mx` y `*.servicios360.com.mx`, 15 años. La llave privada solo se muestra
   una vez; no se guarda en el repo ni en la bitácora.
2. En el proxy:

   ```sh
   sudo cp -a /etc/nginx/tls /etc/nginx/tls.bak-$(date +%Y%m%d)
   sudo tee /etc/nginx/tls/origin.crt >/dev/null   # pegar el certificado, Ctrl-D
   sudo tee /etc/nginx/tls/origin.key >/dev/null   # pegar la llave, Ctrl-D
   sudo chown root:www-data /etc/nginx/tls/origin.key && sudo chmod 640 /etc/nginx/tls/origin.key
   sudo nginx -t && sudo systemctl reload nginx
   ```

3. Comprobar desde la LAN que el proxy ya presenta el certificado nuevo:

   ```sh
   echo | openssl s_client -connect 10.19.5.150:443 -servername cubo.servicios360.com.mx 2>/dev/null \
     | openssl x509 -noout -issuer -dates
   # issuer debe decir "CloudFlare Origin SSL Certificate Authority" y notAfter caer en 2041-2042
   ```

4. Cloudflare → SSL/TLS → Overview → **Full (strict)**. Comprobar
   `curl -s -o /dev/null -w '%{http_code}\n' https://cubo.servicios360.com.mx/health`: con el .244
   encendido, 200; con el .244 apagado, 502 (lo contesta el proxy). Un 526 significa que Cloudflare
   no aceptó el certificado.
5. Reversa: volver a Full en Cloudflare; si hace falta, restaurar `/etc/nginx/tls.bak-*` y recargar.

`nous.fonz.mx` (.29) no pasa por este proxy y no entra en este cambio.

### Cambios de nginx de esta rama

`proxy-publico/nginx/cuboip-publico.conf` trae dos cambios que **no están aplicados en el proxy**:

- `ssl_protocols TLSv1.2 TLSv1.3;` en los dos `server` del 443. Cloudflare habla 1.2 o 1.3 con el origen.
- El log de acceso usa `$peticion_log`, que es `$request` con el valor de `access_token` tapado.

Probados en un contenedor `nginx:1.24` con este archivo: `nginx -t` correcto, TLS 1.1 rechazado
(`alert protocol version`), TLS 1.2 aceptado, y las peticiones `/ari?...access_token=...` quedan en
el log como `access_token=***`.

Para aplicarlos:

```sh
# El archivo del repo usa nombres .lan (PR #6); el proxy aún tiene IP. Si no resuelven, nginx no arranca.
getent hosts inf-superset-01.lan dev-pcm.lan
sudo cp -a /etc/nginx/conf.d/cuboip-publico.conf /etc/nginx/conf.d/cuboip-publico.conf.bak-$(date +%Y%m%d%H%M)
sudo install -m 644 cuboip-publico.conf /etc/nginx/conf.d/cuboip-publico.conf
sudo nginx -t && sudo systemctl reload nginx
```

El log actual ya contiene tokens de sesiones pasadas. Caducan solos; si se quiere limpiar,
`sudo logrotate -f /etc/logrotate.d/nginx` y borrar los rotados.

### Opcional, después de Full (strict): Authenticated Origin Pulls

Hoy el 443 del proxy solo acepta los rangos de Cloudflare por `ufw`. Con esto, además, nginx exige
el certificado de cliente de Cloudflare. Primero se activa en Cloudflare (SSL/TLS → Origin Server →
Authenticated Origin Pulls) y después se agrega al `server` de `cubo.servicios360.com.mx`:

```nginx
ssl_client_certificate /etc/nginx/tls/cloudflare-origin-pull-ca.pem;
ssl_verify_client on;
```

con el certificado público `authenticated_origin_pull_ca.pem` que publica Cloudflare. En el orden
inverso, todo el sitio responde 400. No va en el archivo de esta rama.
