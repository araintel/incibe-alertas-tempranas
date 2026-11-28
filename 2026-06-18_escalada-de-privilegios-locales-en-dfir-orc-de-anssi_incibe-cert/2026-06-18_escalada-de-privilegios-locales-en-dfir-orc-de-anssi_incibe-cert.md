---
titulo: "Escalada de privilegios locales en DFIR-ORC de ANSSI"
slug: "escalada-de-privilegios-locales-en-dfir-orc-de-anssi"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-18 00:00:00"
fecha_publicacion_iso: "2026-06-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Escalada de privilegios", "Software", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-11958"]
territorio: "Internacional"
identificador: "INCIBE-2026-436"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-locales-en-dfir-orc-de-anssi"
---


**INCIBE-CERT publicó el 18 de junio de 2026 el aviso INCIBE-2026-436 de importancia alta (4 sobre 5).**

## Recursos afectados

Versiones de DFIR-ORC anteriores a la 10.2.7 (incluida).

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a DFIR-ORC de ANSSI, una herramienta de código abierto y modular diseñada para recopilar y analizar artefactos forenses en sistemas Microsoft Windows. La vulnerabilidad ha sido descubierta por Rémi Delabrosse y Nicolas Rodrigues de Oppida.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE:

[CVE-2026-11958](https://www.cve.org/CVERecord?id=CVE-2026-11958): CVSS v4.0: 7.3 | CVSS AV:L/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H | CWE-427

## Solución

El equipo de la ANSSI ha mitigado la vulnerabilidad en la versión 10.2.8 y la ha solucionado por completo con una corrección mejorada en la versión 10.3.0.

Solución provisional para versiones anteriores:

No ejecutar desde un directorio demasiado permisivo (v10.8.0).

No ejecutar como Sistema a menos que se configure el directorio temporal (/tempdir) en una ubicación con los permisos adecuados. (<10.2.8).

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-11958](https://www.cve.org/CVERecord?id=CVE-2026-11958) | Media | No | ANSSI |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-locales-en-dfir-orc-de-anssi).
