---
titulo: "[Actualización 26/10/2026] Múltiples vulnerabilidades en FacturaScripts"
slug: "actualizacion-26-10-2026-multiples-vulnerabilidades-en-facturascripts"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Vulnerabilidad"]
cve: ["CVE-2026-11959", "CVE-2026-11960"]
territorio: "Internacional"
identificador: "INCIBE-2026-759"
importancia: "Media"
importancia_nivel: 3
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-facturascripts"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-759 de importancia media (3 sobre 5).**

## Recursos afectados

FacturaScripts: anteriores a la 2026.1.

## Descripción

INCIBE ha coordinado la publicación de 2 vulnerabilidades de severidad media, que afectan a FacturaScripts, un software libre de contabilidad y facturación. Las vulnerabilidades han sido descubiertas por daffi1238 && nandoll.

A estas vulnerabilidades se les han asignado los siguientes códigos, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE de cada vulnerabilidad:

[CVE-2026-11959](https://www.cve.org/CVERecord?id=CVE-2026-11959) y [CVE-2026-11960](https://www.cve.org/CVERecord?id=CVE-2026-11960): CVSS v4.0: 6.9| CVSS AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N | CWE-79

## Solución

Ambas vulnerabilidades han sido solucionadas en los commits de la versión 2026.1 (publicada el 28 de abril de 2026):

https://github.com/NeoRazorX/facturascripts/commit/aa728f642b467bb73bf183067912bd97536d06a6

https://github.com/NeoRazorX/facturascripts/commit/ac32f1e2f5ca8b16b5c8f023a3d8824faa693155.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-11959](https://www.cve.org/CVERecord?id=CVE-2026-11959) | Media | No | FacturaScripts |
| [CVE-2026-11960](https://www.cve.org/CVERecord?id=CVE-2026-11960) | Media | No | FacturaScripts |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-facturascripts).
