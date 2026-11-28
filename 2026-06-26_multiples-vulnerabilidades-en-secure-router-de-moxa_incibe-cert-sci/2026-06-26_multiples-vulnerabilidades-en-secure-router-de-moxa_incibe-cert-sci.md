---
titulo: "Múltiples vulnerabilidades en Secure Router de Moxa"
slug: "multiples-vulnerabilidades-en-secure-router-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-26 00:00:00"
fecha_publicacion_iso: "2026-06-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Infraestructura TIC", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-3867", "CVE-2026-3868"]
territorio: "Internacional"
identificador: "INCIBE-2026-460"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-secure-router-de-moxa-0"
---


**INCIBE-CERT publicó el 26 de junio de 2026 el aviso INCIBE-2026-460 de importancia alta (4 sobre 5).**

## Recursos afectados

TN-4900 SeriesFirmware v3.22 y anteriores.

TN-5900 SeriesFirmware v4.0 y anteriores.

Afectado únicamente por [CVE-2026-3867](https://www.cve.org/CVERecord?id=CVE-2026-3867).

EDR SeriesEDR-8010 SeriesFirmware v3.23 y anteriores.

EDR-G9010 SeriesFirmware v3.23.1 y anteriores.

NAT SeriesNAT-102 SeriesFirmware v3.23 y anteriores.

NAT-108 SeriesFirmware v3.23 y anteriores.

OnCell SeriesOnCell G4302-LTE4 SeriesFirmware v3.23.0 y anteriores.

OnCell G4308-LTE4 SeriesFirmware v3.23.0 y anteriores.

EDF-G1002-BP SeriesFirmware v3.23 y anteriores.

## Descripción

Moxa ha reportado dos vulnerabilidades: 1 de severidad alta y otra media que, en caso de ser explotadas, podrían permitir a un atacante provocar una condición de denegación de servicio o acceder a información sensible almacenada en archivos de configuración.

## Solución

Moxa recomienda actualizar los dispositivos afectados a las versiones de firmware corregidas:

TN-4900 Series: actualizar a firmware v3.24 o posterior;

TN-5900 Series: actualizar a firmware v4.1 o posterior;

EDR-8010 Series: actualizar a firmware v3.24 o posterior;

EDR-G9010 Series: actualizar a firmware v3.24 o posterior;

NAT-102 Series: actualizar a firmware v3.24.3 o posterior;

NAT-108 Series: actualizar a firmware v3.24.3 o posterior;

EDF-G1002-BP Series: actualizar a firmware v3.24 o posterior;

OnCell G4302-LTE4 Series / G4308-LTE4 Series: contactar con el soporte técnico de Moxa para obtener el parche de seguridad correspondiente (v3.24.1).

En caso de no poder aplicar las actualizaciones recomendadas, se aconseja aplicar medidas generales de mitigación, incluyendo la restricción del acceso a la interfaz de administración HTTPS, limitar la exposición de los dispositivos a redes no confiables y aplicar medidas de segmentación de red siguiendo buenas prácticas de seguridad en entornos industriales.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-3867](https://www.cve.org/CVERecord?id=CVE-2026-3867) | Media | No | Moxa |
| [CVE-2026-3868](https://www.cve.org/CVERecord?id=CVE-2026-3868) | Alta | No | Moxa |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-secure-router-de-moxa-0).
