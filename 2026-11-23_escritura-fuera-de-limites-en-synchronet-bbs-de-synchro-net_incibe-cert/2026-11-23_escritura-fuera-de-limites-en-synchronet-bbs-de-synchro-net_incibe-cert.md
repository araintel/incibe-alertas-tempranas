---
titulo: "Escritura fuera de límites en Synchronet BBS de synchro.net"
slug: "escritura-fuera-de-limites-en-synchronet-bbs-de-synchro-net"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-23 00:00:00"
fecha_publicacion_iso: "2026-11-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Vulnerabilidad"]
cve: ["CVE-2026-133646"]
territorio: "Internacional"
identificador: "INCIBE-2026-937"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-synchronet-bbs-de-synchronet"
---


**INCIBE-CERT publicó el 23 de noviembre de 2026 el aviso INCIBE-2026-937 de importancia alta (4 sobre 5).**

## Recursos afectados

Synchronet BBS, versiones 3.20b a 3.21e, con el servicio SSH habilitado.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a Synchronet BBS de synchro.net, software para gestionar sistemas de tablones de anuncios electrónicos (BBS). La vulnerabilidad ha sido descubierta por Antonio Rodríguez.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y tipo de vulnerabilidad CWE:

[CVE-2026-133646](https://www.cve.org/CVERecord?id=CVE-2026-133646): CVSS v4.0: 8.7 | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N | CWE-787

## Solución

La vulnerabilidad ha sido solucionada por el equipo de synchro.net en la rama principal (master) de Synchronet mediante el commit cb6d77dbca (https://gitlab.synchro.net/main/sbbs/-/commit/cb6d77dbca). Se recomienda actualizar a Synchronet v3.22, revisión B o posterior, prevista para finales de 2026, o desplegar una compilación de v3.22a posterior al 19 de noviembre de 2026 que incluya dicho parche.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-133646](https://www.cve.org/CVERecord?id=CVE-2026-133646) | Alta | No | synchro.net |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-synchronet-bbs-de-synchronet).
