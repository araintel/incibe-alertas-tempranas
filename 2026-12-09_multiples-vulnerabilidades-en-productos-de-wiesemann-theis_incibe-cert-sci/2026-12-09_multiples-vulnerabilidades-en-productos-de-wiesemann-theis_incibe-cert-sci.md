---
titulo: "Múltiples vulnerabilidades en productos de Wiesemann & Theis"
slug: "multiples-vulnerabilidades-en-productos-de-wiesemann-theis"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Datos", "Escalada de privilegios", "Inyección", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-85746", "CVE-2026-86047", "CVE-2026-92262"]
territorio: "Internacional"
identificador: "INCIBE-2026-987"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wiesemann-theis-0"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-987 de importancia crítica (5 sobre 5).**

## Recursos afectados

Controladores con MariaDB instalado y las siguientes versiones de firmware.

FTP Data Station 3 (50543), anteriores a 1.31.

Motherbox 3 (50504), anteriores a 1.51.

pure.box 3 (50518), Serial (50520), USB (50519) y Serial / USB (50521), anteriores a 1.84.

pure.box 5 2xNW (50525), anteriores a 2.00.

rule.box Digital (57920), Serial (58920), USB (53920) y hub (55920), anteriores a 1.47.

## Descripción

Wiesemann & Theis, en coordinación con CERT@VDE, ha publicado 4 vulnerabilidades, 2 de severidad crítica, 1 alta y 1 media, en MariaDB. Un atacante podría alterar o extraer datos de los controladores, elevar sus privilegios, interrumpir el servicio o ejecutar código.

## Solución

Descargar del sitio del fabricante el firmware 1.31 para FTP Data Station 3, 1.51 para Motherbox 3, 1.84 para pure.box 3, 2.00 para pure.box 5 y 1.47 para rule.box, o una versión posterior de cada rama. Si no se puede actualizar, desactivar desde la administración web el servidor web y el servicio MariaDB, tras comprobar cómo afectaría a la instalación. Consultar el documento CSAF de VDE-2026-136.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-85746](https://www.cve.org/CVERecord?id=CVE-2026-85746) | Crítica | No | WIESEMANN & THEIS |
| [CVE-2026-92262](https://www.cve.org/CVERecord?id=CVE-2026-92262) | Crítica | No | WIESEMANN & THEIS |
| [CVE-2026-86047](https://www.cve.org/CVERecord?id=CVE-2026-86047) | Alta | No | WIESEMANN & THEIS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wiesemann-theis-0).
