---
titulo: "Inyección SQL en productos de Nemon"
slug: "inyeccion-sql-en-productos-de-nemon"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-08 00:00:00"
fecha_publicacion_iso: "2026-06-08T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Denegación de servicio - DoS - DDoS", "Inyección", "Sector energía", "Vulnerabilidad"]
cve: ["CVE-2026-10731"]
territorio: "Internacional"
identificador: "INCIBE-2026-402"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-productos-de-nemon"
---


**INCIBE-CERT publicó el 8 de junio de 2026 el aviso INCIBE-2026-402 de importancia crítica (5 sobre 5).**

## Recursos afectados

Nemon Trade Energy y Nemon Trade Energy CRM en las versiones 2.95.55.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad crítica, que afecta a Trade Energy y Trade Energy CRM de Nemon, un software de gestión integral (ERP) para comercializadoras de electricidad y gas. La vulnerabilidad ha sido descubierta por Adrià Alavedra Palacios.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE:

[CVE-2026-10731](https://www.cve.org/CVERecord?id=CVE-2026-10731): CVSS v4.0: 9.3 | CVSS AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N | CWE-89

## Solución

La vulnerabilidad reportada fue completamente mitigada por el equipo de Nemon el 26/05/2026. No se tiene constancia de que la vulnerabilidad haya sido explotada, ni de que haya tenido impacto alguno sobre clientes o datos gestionados por la plataforma.

Al tratarse de una solución SaaS, la corrección fue aplicada de forma centralizada por Nemon, sin requerir ninguna acción por parte de los clientes. La vulnerabilidad ha sido corregida y no resulta explotable en la actualidad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10731](https://www.cve.org/CVERecord?id=CVE-2026-10731) | Critical | No | Nemon |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-productos-de-nemon).
