---
titulo: "Múltiples vulnerabilidades en ScadaLTS"
slug: "multiples-vulnerabilidades-en-scadalts"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-13 00:00:00"
fecha_publicacion_iso: "2026-08-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Código arbitrario", "Control de acceso", "HMI", "RCE", "SCADA", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-19656", "CVE-2026-19657"]
territorio: "Internacional"
identificador: "INCIBE-2026-554"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-scadalts"
---


**INCIBE-CERT publicó el 13 de agosto de 2026 el aviso INCIBE-2026-554 de importancia crítica (5 sobre 5).**

## Recursos afectados

ScadaLTS versión 2.7.8.1.

## Descripción

Tenable ha informado de 2 vulnerabilidades en la aplicación SCADA/HMI de código abierto basada en web ScadaLTS, siendo una de ellas critica y otra media, que podrían permitir la ejecución de código en el contexto del proceso del servidor ScadaLTS (root), lo que conlleva el compromiso total del host o ejecutar código JavaScript arbitrario en el contexto de la sesión del navegador de la víctima.

## Solución

El desarrollador informó a Tenable de la solución de esta vulnerabilidad en la versión 2.8.2 y facilitó la versión candidata 2.8.1 que solucionaba también la vulnerabilidad, sin que hasta el momento esas versiones se hayan publicado. Tenable recomienda actualizar a la versión 2.8.1 o 2.8.2, o a una posterior, una vez que esté disponible.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-19656](https://www.cve.org/CVERecord?id=CVE-2026-19656) | Crítica | No | ScadaLTS |
| [CVE-2026-19657](https://www.cve.org/CVERecord?id=CVE-2026-19657) | Media | No | ScadaLTS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-scadalts).
