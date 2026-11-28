---
titulo: "Lectura fuera de límites en Leptonica de Dan Bloomberg"
slug: "lectura-fuera-de-limites-en-leptonica-de-dan-bloomberg"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-18 00:00:00"
fecha_publicacion_iso: "2026-11-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Confidencialidad", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-112213"]
territorio: "Internacional"
identificador: "INCIBE-2026-912"
importancia: "Media"
importancia_nivel: 3
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/lectura-fuera-de-limites-en-leptonica-de-dan-bloomberg"
---


**INCIBE-CERT publicó el 18 de noviembre de 2026 el aviso INCIBE-2026-912 de importancia media (3 sobre 5).**

## Recursos afectados

Leptonica 1.87.0 (commit 13275a2), en compilaciones con soporte JPEG 2000 habilitado mediante HAVE_LIBJP2K / OpenJPEG.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad media que afecta a Leptonica de Dan Bloomberg, una biblioteca de código abierto para el procesamiento y análisis de imágenes. La vulnerabilidad ha sido descubierta por Daniel Fernandez Bleda del equipo de Internet Security Auditors.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y tipo de vulnerabilidad CWE:

[CVE-2026-112213](https://www.cve.org/CVERecord?id=CVE-2026-112213): CVSS v4.0: 6.9 | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N | CWE-125.

## Solución

El fabricante ha confirmado la corrección en el archivo jp2kio.c de la rama principal master del repositorio oficial de Leptonica. Se recomienda incorporar la corrección y recompilar la biblioteca.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-112213](https://www.cve.org/CVERecord?id=CVE-2026-112213) | Media | No | Dan Bloomberg |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/lectura-fuera-de-limites-en-leptonica-de-dan-bloomberg).
