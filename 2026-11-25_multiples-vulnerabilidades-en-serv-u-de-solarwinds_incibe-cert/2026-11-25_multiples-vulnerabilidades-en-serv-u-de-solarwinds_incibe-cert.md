---
titulo: "[Actualización 26/11/2026] Múltiples vulnerabilidades en Serv-U de SolarWinds"
slug: "actualizacion-26-11-2026-multiples-vulnerabilidades-en-serv-u-de-solarwinds"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Escalada de privilegios", "Intercambio de archivos", "Linux", "Permisos", "Remoto", "Vulnerabilidad"]
cve: ["CVE-2026-123167", "CVE-2026-123168", "CVE-2026-123172", "CVE-2026-75803", "CVE-2026-82315", "CVE-2026-82316", "CVE-2026-82319", "CVE-2026-82320", "CVE-2026-82321", "CVE-2026-82322"]
territorio: "Internacional"
identificador: "INCIBE-2026-950"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-serv-u-de-solarwinds-0"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-950 de importancia crítica (5 sobre 5).**

## Recursos afectados

SolarWinds Serv-U 2026.3 y versiones anteriores, en Linux y Windows. El impacto máximo corresponde a las instalaciones en Linux.

## Descripción

SolarWinds ha publicado 2 vulnerabilidades de severidad crítica en Serv-U para Linux. Un atacante remoto que ya disponga de privilegios elevados en Serv-U podría obtener los del usuario root y tomar el control del servidor Linux. SolarWinds también identifica afectación en Windows, con un impacto menor.

[Actualización 26/11/2026]

SolarWinds ha publicado la relación completa de correcciones de Serv-U 2026.4. Incluye 18 vulnerabilidades propias, 9 de severidad crítica, 2 altas y 7 medias, además de 11 vulnerabilidades de componentes de terceros. Las 2 vulnerabilidades del aviso inicial están incluidas en ese total.

La explotación de los fallos críticos de Serv-U podría permitir a usuarios con permisos administrativos limitados elevar sus privilegios, acceder a archivos protegidos o modificarlos y, en determinados casos, ejecutar código. El impacto máximo de estos fallos corresponde a las instalaciones en Linux.

## Solución

Actualizar las instalaciones de Serv-U 2026.3 y anteriores a Serv-U 2026.4. Esta versión corrige ambas vulnerabilidades en Linux y Windows. Comprobar la versión instalada después de aplicar la actualización.

[Actualización 26/11/2026]

Actualizar a SolarWinds Serv-U 2026.4, que incorpora las correcciones propias y las de sus componentes. Si se omiten versiones intermedias, revisar también sus requisitos y cambios antes de actualizar, como indica el fabricante en las notas de Serv-U 2026.4.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123168](https://www.cve.org/CVERecord?id=CVE-2026-123168) | Crítica | No | SOLARWINDS |
| [CVE-2026-123172](https://www.cve.org/CVERecord?id=CVE-2026-123172) | Crítica | No | SOLARWINDS |
| [CVE-2026-82315](https://www.cve.org/CVERecord?id=CVE-2026-82315) | Crítica | No | SOLARWINDS |
| [CVE-2026-82316](https://www.cve.org/CVERecord?id=CVE-2026-82316) | Crítica | No | SOLARWINDS |
| [CVE-2026-82319](https://www.cve.org/CVERecord?id=CVE-2026-82319) | Crítica | No | SOLARWINDS |
| [CVE-2026-82320](https://www.cve.org/CVERecord?id=CVE-2026-82320) | Crítica | No | SOLARWINDS |
| [CVE-2026-82321](https://www.cve.org/CVERecord?id=CVE-2026-82321) | Crítica | No | SOLARWINDS |
| [CVE-2026-82322](https://www.cve.org/CVERecord?id=CVE-2026-82322) | Crítica | No | SOLARWINDS |
| [CVE-2026-123167](https://www.cve.org/CVERecord?id=CVE-2026-123167) | Crítica | No | SOLARWINDS |
| [CVE-2026-75803](https://www.cve.org/CVERecord?id=CVE-2026-75803) | Crítica | No | OPENSSL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-serv-u-de-solarwinds-0).
