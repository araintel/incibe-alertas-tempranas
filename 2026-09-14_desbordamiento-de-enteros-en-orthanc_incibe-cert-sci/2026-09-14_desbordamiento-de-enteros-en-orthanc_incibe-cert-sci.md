---
titulo: "Desbordamiento de enteros en Orthanc"
slug: "desbordamiento-de-enteros-en-orthanc"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-14 00:00:00"
fecha_publicacion_iso: "2026-09-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Aviso", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Sector sanitario - salud", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-87020"]
territorio: "Internacional"
identificador: "INCIBE-2026-625"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-enteros-en-orthanc"
---


**INCIBE-CERT publicó el 14 de septiembre de 2026 el aviso INCIBE-2026-625 de importancia alta (4 sobre 5).**

## Recursos afectados

Orthanc DICOM Server en versiones anteriores a la 1.13.0.

## Descripción

Andrej Tomci ha reportado 1 vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante remoto autenticado escribir más allá del final de una asignación de memoria dinámica cuando Orthanc decodifica una imagen PNG o JPEG proporcionada por el atacante, lo que resultaría en un fallo del proceso Orthanc y una condición de denegación de servicio (DoS).

## Solución

El fabricante recomienda actualizar Orthanc DICOM Server a la versión 1.13.0.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-87020](https://www.cve.org/CVERecord?id=CVE-2026-87020) | Alta | No | Orthanc |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-enteros-en-orthanc).
