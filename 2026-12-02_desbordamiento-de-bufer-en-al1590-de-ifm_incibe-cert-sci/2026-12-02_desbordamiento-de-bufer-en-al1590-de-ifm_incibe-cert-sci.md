---
titulo: "Desbordamiento de búfer en AL1590 de ifm"
slug: "desbordamiento-de-bufer-en-al1590-de-ifm"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-968"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-al1590-de-ifm"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-968 de importancia crítica (5 sobre 5).**

## Recursos afectados

ifm AL1590 con firmware 1.7.0.2 o anterior.

## Descripción

ifm, en colaboración con CERT@VDE, ha informado sobre 1 vulnerabilidad de severidad crítica en el dispositivo AL1590. Si el equipo procesara datos comprimidos con Brotli controlados por un atacante, este podría provocar la caída del proceso, leer o alterar datos de su memoria o ejecutar código con los permisos del proceso afectado.

## Solución

Actualizar el firmware del AL1590 a la versión 1.8.0.1, identificada por ifm en su boletín de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | IFM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-al1590-de-ifm).
