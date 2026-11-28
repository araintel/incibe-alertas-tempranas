---
titulo: "Múltiples vulnerabilidades en productos de Hitachi Energy"
slug: "multiples-vulnerabilidades-en-productos-de-hitachi-energy"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "Path Traversal", "Sector energía", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2010-2965", "CVE-2014-9195", "CVE-2023-46143", "CVE-2026-34197", "CVE-2026-7395", "CVE-2026-8065", "CVE-2026-8066"]
territorio: "Internacional"
identificador: "INCIBE-2026-710"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hitachi-energy-2"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-710 de importancia crítica (5 sobre 5).**

## Recursos afectados

Hitachi Energy Asset Suite, versiones 9.9.0 y anteriores;

Hitachi Energy SOI, desde la versión 2.0.0 hasta la 2.2.0, incluidas;

Hitachi Energy RTU500 Series CMU Firmware, versiones 11.x y anteriores, actualmente fuera de soporte.

## Descripción

EDF ha informado sobre 2 vulnerabilidades y Dragos sobre otras 6, mientras que Hitachi Energy ha publicado una vulnerabilidad adicional. En total se han identificado 9 vulnerabilidades: 4 de severidad crítica, 3 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir el acceso no autorizado, la ejecución de comandos, la modificación de archivos o firmware, la divulgación de información y la denegación de servicio.

## Solución

Aplicar las siguientes actualizaciones o medidas:

Asset Suite: actualizar a la versión 9.9.1 cuando esté disponible. Como mitigación temporal, deshabilitar HTTPPublishAdapterTestServlet y valorar la desactivación de PropertiesReloadServlet, CacheFlushServlet, MetadataCacheFlushServlet y ResourceBundleReloadServlet si no son necesarios.

SOI: instalar el parche SOI EP2, que actualiza el intermediario de mensajería ActiveMQ utilizado por SOI Core a la versión 5.19.5.

RTU500: migrar a la versión 12.7.8, 13.9.1 o una versión posterior compatible. Las versiones 11.x y anteriores han alcanzado el fin de su vida útil y no reciben actualizaciones de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-8065](https://www.cve.org/CVERecord?id=CVE-2026-8065) | Crítica | No | HITACHI ENERGY |
| [CVE-2026-8066](https://www.cve.org/CVERecord?id=CVE-2026-8066) | Crítica | No | HITACHI ENERGY |
| [CVE-2010-2965](https://www.cve.org/CVERecord?id=CVE-2010-2965) | Crítica | No | HITACHI ENERGY |
| [CVE-2014-9195](https://www.cve.org/CVERecord?id=CVE-2014-9195) | Crítica | No | HITACHI ENERGY |
| [CVE-2026-7395](https://www.cve.org/CVERecord?id=CVE-2026-7395) | Alta | No | HITACHI ENERGY |
| [CVE-2026-34197](https://www.cve.org/CVERecord?id=CVE-2026-34197) | Alta | No | HITACHI ENERGY |
| [CVE-2023-46143](https://www.cve.org/CVERecord?id=CVE-2023-46143) | Alta | No | HITACHI ENERGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hitachi-energy-2).
