---
titulo: "Múltiples vulnerabilidades en productos de Bosch"
slug: "multiples-vulnerabilidades-en-productos-de-bosch"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-01 00:00:00"
fecha_publicacion_iso: "2026-09-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-42804", "CVE-2026-42805", "CVE-2026-42806", "CVE-2026-42807", "CVE-2026-42808"]
territorio: "Internacional"
identificador: "INCIBE-2026-594"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-bosch-2"
---


**INCIBE-CERT publicó el 1 de septiembre de 2026 el aviso INCIBE-2026-594 de importancia alta (4 sobre 5).**

## Recursos afectados

Bosch Sensortec COINES_SDK: versión 2.0 y posteriores hasta la 2.12.2;

Bosch Sensortec BHI385 SensorAPI (C Library): versión 1.1.0 y posteriores hasta la 2.1.0;

Bosch Sensortec BME690 SensorAPI (C): versión 1.0.1 y posteriores hasta la 1.0.3;

Bosch Sensortec BHI360_SensorAPI (C-Library): versión 2.1.0 y posteriores hasta la 2.2.0.

## Descripción

Bosch ha publicado 5 vulnerabilidades: 3 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir a un atacante ejecutar código arbitrario o provocar una denegación de servicio.

## Solución

Bosch recomienda a los usuarios de los componentes afectados que actualicen a las últimas versiones de software parcheadas:

BHI360 / BHI385 SensorAPI: aplicar las últimas actualizaciones de la API que imponen comprobaciones de límites en las cargas útiles de depuración.

BME690 SensorAPI: actualizar a la versión v1.0.4 o superior.

COINES SDK: actualizar a la versión 2.12.3 o superior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-42804](https://www.cve.org/CVERecord?id=CVE-2026-42804) | Alta | No | BOSCH |
| [CVE-2026-42805](https://www.cve.org/CVERecord?id=CVE-2026-42805) | Alta | No | BOSCH |
| [CVE-2026-42807](https://www.cve.org/CVERecord?id=CVE-2026-42807) | Alta | No | BOSCH |
| [CVE-2026-42806](https://www.cve.org/CVERecord?id=CVE-2026-42806) | Media | No | BOSCH |
| [CVE-2026-42808](https://www.cve.org/CVERecord?id=CVE-2026-42808) | Media | No | BOSCH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-bosch-2).
