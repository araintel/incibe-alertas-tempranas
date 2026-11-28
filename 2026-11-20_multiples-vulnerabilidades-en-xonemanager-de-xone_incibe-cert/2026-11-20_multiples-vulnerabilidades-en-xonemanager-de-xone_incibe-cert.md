---
titulo: "Múltiples vulnerabilidades en XOneManager de XOne"
slug: "multiples-vulnerabilidades-en-xonemanager-de-xone"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-20 00:00:00"
fecha_publicacion_iso: "2026-11-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Escalada de privilegios", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-124767", "CVE-2026-124768", "CVE-2026-124769", "CVE-2026-124770", "CVE-2026-124771", "CVE-2026-124772"]
territorio: "Internacional"
identificador: "INCIBE-2026-930"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-xonemanager-de-xone"
---


**INCIBE-CERT publicó el 20 de noviembre de 2026 el aviso INCIBE-2026-930 de importancia crítica (5 sobre 5).**

## Recursos afectados

XOneManager de XOne, versión 3.8.3.0.

## Descripción

INCIBE ha coordinado la publicación de 6 vulnerabilidades que afectan a XOneManager 3.8.3.0 de XOne, una herramienta para gestionar dispositivos y aplicaciones empresariales. Dos se han valorado provisionalmente como críticas y dos como altas. Las otras dos son de severidad media. Las vulnerabilidades han sido descubiertas por Arnau Vila Blanquer.

A estas vulnerabilidades se les han asignado los siguientes identificadores CVE. Para cada uno se indica la puntuación base CVSS v4.0, el vector y la clasificación CWE.

[CVE-2026-124767](https://www.cve.org/CVERecord?id=CVE-2026-124767): CVSS v4.0: 8.7 | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N | CWE-862

[CVE-2026-124768](https://www.cve.org/CVERecord?id=CVE-2026-124768): CVSS v4.0: 8.7 | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N | CWE-639

[CVE-2026-124769](https://www.cve.org/CVERecord?id=CVE-2026-124769) y [CVE-2026-124771](https://www.cve.org/CVERecord?id=CVE-2026-124771): CVSS v4.0: 5.3 | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N | CWE-862

[CVE-2026-124770](https://www.cve.org/CVERecord?id=CVE-2026-124770) y [CVE-2026-124772](https://www.cve.org/CVERecord?id=CVE-2026-124772): CVSS v4.0: 9.4 | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:H/SI:H/SA:L | CWE-862

## Solución

XOne ha corregido las vulnerabilidades en XOneManager 4.0.7.6. El servidor comprueba ahora el rol y los permisos del usuario en todas las operaciones de la API. Se recomienda actualizar a la versión 4.0.7.6 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-124770](https://www.cve.org/CVERecord?id=CVE-2026-124770) | Crítica | No | XONE |
| [CVE-2026-124772](https://www.cve.org/CVERecord?id=CVE-2026-124772) | Crítica | No | XONE |
| [CVE-2026-124767](https://www.cve.org/CVERecord?id=CVE-2026-124767) | Alta | No | XONE |
| [CVE-2026-124768](https://www.cve.org/CVERecord?id=CVE-2026-124768) | Alta | No | XONE |
| [CVE-2026-124769](https://www.cve.org/CVERecord?id=CVE-2026-124769) | Media | No | XONE |
| [CVE-2026-124771](https://www.cve.org/CVERecord?id=CVE-2026-124771) | Media | No | XONE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-xonemanager-de-xone).
