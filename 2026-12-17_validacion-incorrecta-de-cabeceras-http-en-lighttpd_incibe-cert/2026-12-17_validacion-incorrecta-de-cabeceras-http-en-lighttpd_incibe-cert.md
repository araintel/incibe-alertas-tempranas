---
titulo: "Validación incorrecta de cabeceras HTTP en lighttpd"
slug: "validacion-incorrecta-de-cabeceras-http-en-lighttpd"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Vulnerabilidad"]
cve: ["CVE-2026-10730"]
territorio: "Internacional"
identificador: "INCIBE-2026-1042"
importancia: "Media"
importancia_nivel: 3
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-de-cabeceras-http-en-lighttpd"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1042 de importancia media (3 sobre 5).**

## Recursos afectados

lighttpd, versiones anteriores a 1.4.83, cuando se utilizan los componentes mod_cgi, mod_fastcgi, mod_scgi o SSI.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad media que afecta a lighttpd, un servidor web de código abierto. La vulnerabilidad ha sido descubierta por Pablo Ruiz.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector CVSS y tipo de vulnerabilidad CWE:

[CVE-2026-10730](https://www.cve.org/CVERecord?id=CVE-2026-10730): CVSS v4.0: 6.3 | CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N | CWE-20

## Solución

lighttpd publicó la versión 1.4.83, que corrige la vulnerabilidad, el 14/06/2026. Se recomienda actualizar a esta versión o a una posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10730](https://www.cve.org/CVERecord?id=CVE-2026-10730) | Media | No | LIGHTTPD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-de-cabeceras-http-en-lighttpd).
