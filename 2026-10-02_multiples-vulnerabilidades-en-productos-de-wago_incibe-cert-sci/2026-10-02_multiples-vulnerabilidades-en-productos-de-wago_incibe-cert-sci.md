---
titulo: "Múltiples vulnerabilidades en productos de WAGO"
slug: "multiples-vulnerabilidades-en-productos-de-wago"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-02 00:00:00"
fecha_publicacion_iso: "2026-10-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Path Traversal", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-41700", "CVE-2025-41738", "CVE-2025-41739", "CVE-2025-41753"]
territorio: "Internacional"
identificador: "INCIBE-2026-688"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wago-2"
---


**INCIBE-CERT publicó el 2 de octubre de 2026 el aviso INCIBE-2026-688 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones de firmware anteriores a la 4.10.0 (FW32) y versiones personalizadas anteriores a la 4.10.0 (70) de:

0750-811x-xxxx-xxxx;

0751-9x01;

0752-8303/8000-0002;

0762-340x;

0762-420x/8000-000x;

0762-430x/8000-000x;

0762-520x/8000-000x;

0762-530x/8000-000x;

0762-620x/8000-000x;

0762-630x/8000-000x;

750-821x-xxx-xxx.

Versiones de firmware anteriores a la 4.8.9 (FW30) y versiones personalizadas anteriores a la 4.8.9 (70) de:

0750-811x-xxxx-xxxx;

0750-821x-xxx-xxx;

0751-9x01;

0752-8303-8000-0002;

0762-340x;

0762-420x-8000-000x;

0762-430x-8000-000x;

0762-520x-8000-000x;

0762-530x-8000-000x;

0762-620x-8000-000x;

0762-630x-8000-000x.

## Descripción

WAGO ha publicado 4 vulnerabilidades: 1 de severidad crítica, 1 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir la lectura o modificación de archivos, la ejecución de código arbitrario, el compromiso completo del dispositivo o provocar una denegación de servicio (DoS).

## Solución

Para las vulnerabilidades de CODESYS Control, actualizar el firmware a la versión 4.10.0 (FW32) o posterior.

Para la vulnerabilidad de BACnet File Object, actualizar el firmware a la versión 4.8.9 (FW30) o posterior.

Para las versiones de firmware personalizadas, contactar con el soporte de WAGO para obtener la última versión disponible.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-41753](https://www.cve.org/CVERecord?id=CVE-2025-41753) | Crítica | No | WAGO |
| [CVE-2025-41738](https://www.cve.org/CVERecord?id=CVE-2025-41738) | Alta | No | WAGO |
| [CVE-2025-41739](https://www.cve.org/CVERecord?id=CVE-2025-41739) | Media | No | WAGO |
| [CVE-2025-41700](https://www.cve.org/CVERecord?id=CVE-2025-41700) | Media | No | WAGO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wago-2).
