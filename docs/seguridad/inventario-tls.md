# Inventario de certificados TLS del proxy público

Corte: 2027-01-01 10:05 UTC. Alcance: los nombres y destinos con TLS que aparecen en
`proxy-publico/nginx/cuboip-publico.conf`. Todas las consultas son de solo lectura
(`openssl s_client`); no se cambió nada en el proxy, en Cloudflare ni en los servidores.

## Certificados

| # | Qué es | Dirección consultada | Sujeto (CN) y nombres | Emisor | Válido desde | Vence | Estado |
|---|---|---|---|---|---|---|---|
| 1 | Borde público (Cloudflare), lo que ve el navegador | `cubo.servicios360.com.mx:443` | `servicios360.com.mx`; SAN `servicios360.com.mx`, `*.servicios360.com.mx` | Google Trust Services, `WE6` | 2026-12-30 | 2027-03-30 | Vigente. Cloudflare lo renueva solo (90 días). |
| 2 | Origen: nginx del proxy (`inf-proxy-cuboip-01`, 10.19.5.150) | `10.19.5.150:443`, SNI `cubo.servicios360.com.mx` | `cubo.servicios360.com.mx`; SAN `cubo.servicios360.com.mx`, `analitica.servicios360.com.mx`, `*.servicios360.com.mx` | Autofirmado (emisor igual al sujeto) | 2026-09-30 | **2026-10-30** | **Vencido hace 63 días.** Funciona solo porque Cloudflare está en modo Full (no estricto). |
| 3 | Destino `cuboip_analitica` (Superset, `inf-superset-01.lan`, 10.19.5.162) | `10.19.5.162:443` | `superset.cuboip`; SAN IP `10.19.5.243`, `superset.cuboip`, `dev-superset-cuboip-01` | CA interna `CuboIP Desarrollo CA` (Analytics 360) | 2026-09-30 | 2029-01-02 | Vigente. El SAN trae la IP anterior (.243) y no la actual (.162) ni el nombre `.lan`. |
| 4 | Destino `cuboip_horus` (horus en 10.19.5.244:7143) | `10.19.5.244:7143` | Sin dato | Sin dato | Sin dato | Sin dato | **No se pudo consultar:** el .244 está apagado o desconectado. Según el comentario del proxy, el despliegue monta un certificado de la CA interna `CuboIP Desarrollo CA`; si no se monta, la imagen de horus trae uno autofirmado `CN=horus` de 825 días. |

Los demás destinos del proxy (`cuboip_amon` .244:7101, `cuboip_s3` .244:7110, thot .244:8088 y
`dev-pcm.lan:32010`) van por HTTP dentro de la LAN: no tienen certificado que inventariar.

`analitica.servicios360.com.mx` aparece en el SAN del certificado 2, pero no resuelve en DNS público
y no hay `server_name` para ese nombre: la analítica se publica como ruta `/analitica` de
`cubo.servicios360.com.mx`.

## Acciones que requiere

1. **Certificado 2 (alta):** cargar el certificado Origin CA de Cloudflare en el proxy y pasar
   Cloudflare a Full (strict). El procedimiento exacto está en
   `docs/red-nat-turn-mafdet-origin-ca.md` (PR #8). Un Origin CA dura hasta 15 años; anotar aquí su
   vencimiento cuando se cargue.
2. **Certificado 3 (media):** emitir de nuevo con la CA interna e incluir `inf-superset-01.lan` y
   10.19.5.162 en el SAN. La CA está en el .244, así que depende de que ese equipo encienda. Hoy el
   proxy no valida el certificado del destino (`proxy_ssl_verify off`), por eso no falla.
3. **Certificado 4:** repetir la consulta cuando el .244 esté encendido.
4. **Certificado 1:** sin acción. Revisar en este inventario que la fecha avance en cada corte.

## Cómo repetir la consulta

```bash
consulta() {  # consulta <host:puerto> <SNI>
  echo | openssl s_client -connect "$1" -servername "$2" 2>/dev/null \
    | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
}
consulta cubo.servicios360.com.mx:443 cubo.servicios360.com.mx   # borde público
consulta 10.19.5.150:443 cubo.servicios360.com.mx                # origen (desde la LAN o la VPN)
consulta 10.19.5.162:443 superset.cuboip                         # Superset
consulta 10.19.5.244:7143 horus                                  # horus
```

Repetir el corte cada mes y 30 días antes de cada vencimiento.
