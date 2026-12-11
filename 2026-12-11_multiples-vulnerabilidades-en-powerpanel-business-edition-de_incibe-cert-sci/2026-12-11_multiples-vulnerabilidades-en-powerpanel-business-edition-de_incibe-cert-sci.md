---
titulo: "Múltiples vulnerabilidades en PowerPanel Business Edition de CyberPower"
slug: "multiples-vulnerabilidades-en-powerpanel-business-edition-de-cyberpower"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Aplicación", "Autenticación", "Código arbitrario", "Control de acceso", "Electricidad", "Escalada de privilegios", "Intercambio de archivos", "Path Traversal", "Sector energía", "Sistemas de control industrial", "Software", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-120992", "CVE-2026-123004"]
territorio: "Internacional"
identificador: "INCIBE-2026-1014"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-powerpanel-business-edition-de-cyberpower"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1014 de importancia crítica (5 sobre 5).**

## Recursos afectados

CyberPower PowerPanel Business Edition (PPBE), versión 4.12.4.

## Descripción

Nathe ha informado a CyberPower Systems y a CISA sobre 2 vulnerabilidades en PowerPanel Business Edition (PPBE), 1 de severidad crítica y 1 alta. Un usuario autenticado podría cargar archivos de cualquier tipo en el sistema. En Windows, un administrador de la aplicación también podría ejecutar código arbitrario con privilegios elevados al importar un perfil manipulado.

## Solución

Actualizar PowerPanel Business a la versión 4.13, que corrige ambas vulnerabilidades. Consultar el aviso del fabricante y descargar el instalador correspondiente al sistema operativo. Para los equipos con Windows, utilizar la página de descarga de PowerPanel Business para Windows.

Tras la instalación, comprobar que el programa muestra la versión 4.13 y que los dispositivos de alimentación siguen comunicándose con la aplicación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123004](https://www.cve.org/CVERecord?id=CVE-2026-123004) | Crítica | No | CYBERPOWER |
| [CVE-2026-120992](https://www.cve.org/CVERecord?id=CVE-2026-120992) | Alta | No | CYBERPOWER |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-powerpanel-business-edition-de-cyberpower).
