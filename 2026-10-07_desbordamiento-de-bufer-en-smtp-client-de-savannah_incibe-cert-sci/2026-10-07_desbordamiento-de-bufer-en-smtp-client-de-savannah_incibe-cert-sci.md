---
titulo: "Desbordamiento de búfer en SMTP Client de Savannah"
slug: "desbordamiento-de-bufer-en-smtp-client-de-savannah"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Desbordamiento", "Librerías de Software", "RCE", "Sistemas embebidos", "Vulnerabilidad"]
cve: ["CVE-2026-15340"]
territorio: "Internacional"
identificador: "INCIBE-2026-709"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-smtp-client-de-savannah"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-709 de importancia crítica (5 sobre 5).**

## Recursos afectados

Savannah lwIP SMTP Client, versión 2.2.1.

## Descripción

xchglabs ha informado sobre una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto provocar un fallo en el dispositivo o ejecutar código.

## Solución

Aplicar el parche patch_125_smtp_txbuf.diff, disponible en el commit 614420f82c8729d070e01464c0dddb3c9525c772.

Tras aplicar la corrección, se deberán recompilar y desplegar nuevamente el firmware o las aplicaciones que incorporen el componente afectado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-15340](https://www.cve.org/CVERecord?id=CVE-2026-15340) | Crítica | No | SAVANNAH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-smtp-client-de-savannah).
