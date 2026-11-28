---
titulo: "Consumo de memoria descontrolado en el decodificador JPX de Poppler de Innodata Labs"
slug: "consumo-de-memoria-descontrolado-en-el-decodificador-jpx-de-poppler-de-innodata-labs"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-25 00:00:00"
fecha_publicacion_iso: "2026-08-25T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Vulnerabilidad"]
cve: ["CVE-2026-12600"]
territorio: "Internacional"
identificador: "INCIBE-2026-579"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/consumo-de-memoria-descontrolado-en-el-decodificador-jpx-de-poppler-de-innodata"
---


**INCIBE-CERT publicó el 25 de agosto de 2026 el aviso INCIBE-2026-579 de importancia alta (4 sobre 5).**

## Recursos afectados

Decodificador interno JPX de Poppler, versiones afectadas del fork desarrollado por Innodata Labs.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta al decodificador interno JPX del fork de Poppler de Innodata Labs, que consiste en un conjunto de herramientas para el renderizado y procesamiento de documentos. La vulnerabilidad ha sido descubierta por Marc Rivero lopez.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE:

[CVE-2026-12600](https://www.cve.org/CVERecord?id=CVE-2026-12600): CVSS v4.0: 8.7 | CVSS AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N | CWE-400

## Solución

No hay solución reportada por el momento para el fork mantenido por Innodata Labs.

Por otra parte, Poppler ha eliminado el código del decodificador JPX.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-12600](https://www.cve.org/CVERecord?id=CVE-2026-12600) | Alta | No | Innodata Labs |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/consumo-de-memoria-descontrolado-en-el-decodificador-jpx-de-poppler-de-innodata).
