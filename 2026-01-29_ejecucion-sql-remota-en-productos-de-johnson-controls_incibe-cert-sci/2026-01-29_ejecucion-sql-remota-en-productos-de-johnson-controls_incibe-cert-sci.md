---
titulo: "Ejecución SQL remota en productos de Johnson Controls"
slug: "ejecucion-sql-remota-en-productos-de-johnson-controls"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-01-29 00:00:00"
fecha_publicacion_iso: "2026-01-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-21654"]
territorio: "Internacional"
identificador: ""
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ejecucion-sql-remota-en-productos-de-johnson-controls"
---


**INCIBE-CERT publicó el 29 de enero de 2026 este aviso de importancia crítica (5 sobre 5).**

## Recursos afectados

Servidor de aplicaciones y datos (ADS) instalado con SQL Express implementado como parte de la instalación de Metasys en las versiones anteriores de 14.1, incluida.

Servidor de aplicaciones y datos ampliado (ADX) instalado con SQL Express implementado como parte de la instalación de Metasys en la versión 14.1.

LCS8500 o NAE8500 instalado con SQL Express implementado como parte de la instalación de Metasys versiones desde la versión 12.0 hasta 14.1.

Herramienta de configuración del sistema (SCT) instalada con SQL Express implementado como parte de la instalación de SCT en las versiones anteriores a 17.1, incluida.

Herramienta de configuración del controlador (CCT) instalada con SQL Express implementado como parte de la instalación de CCT en las versiones anteriores a 17.0, incluida.

## Descripción

Johnson Controls ha reportado sobre 1 vulnerabilidad crítica que, en caso de ser explotada podría permitir a un atacante poder ejecutar comandos SQL de forma remota y como consecuencia, alterar o borrar datos.

## Solución

El fabricante Johnson Controls recomienda descargar y ejecutar el parche de Metasys para GIV-165989 para los productos afectados.

Como medidas de mitigación, se recomienda cerrar el puerto TCP entrante 1433.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-21654](https://www.cve.org/CVERecord?id=CVE-2026-21654) | Crítica | No | johnsoncontrols |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ejecucion-sql-remota-en-productos-de-johnson-controls).
