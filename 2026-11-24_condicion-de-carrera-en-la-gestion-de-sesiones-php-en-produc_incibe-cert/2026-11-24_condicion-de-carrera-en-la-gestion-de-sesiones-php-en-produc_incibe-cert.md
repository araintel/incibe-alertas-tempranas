---
titulo: "[Actualización 02/12/2026] Condición de carrera en la gestión de sesiones PHP en productos de Cisco"
slug: "actualizacion-02-12-2026-condicion-de-carrera-en-la-gestion-de-sesiones-php-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Código arbitrario", "Comunicaciones y redes", "PHP", "RCE", "Vulnerabilidad", "Wireless"]
cve: ["CVE-2026-126714"]
territorio: "Internacional"
identificador: "INCIBE-2026-942"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/condicion-de-carrera-en-la-gestion-de-sesiones-php-en-productos-de-cisco"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-942 de importancia crítica (5 sobre 5).**

## Recursos afectados

Cisco Ultra-Reliable Wireless Backhaul (URWB) y Unified Industrial Wireless Software.

Cisco Expressway Series y Expressway Select Series.

## Descripción

Leo Lin y Asahi han informado sobre 1 vulnerabilidad de severidad crítica en la gestión de sesiones de PHP, conocida como phpAfterShell. Cisco ha confirmado que afecta a varios de sus productos. En determinadas condiciones, un atacante remoto podría corromper datos de sesión o ejecutar código con los permisos de la aplicación.

## Solución

Para los productos inalámbricos identificados en la ficha CSCwx94501, Cisco prevé las versiones 26.2.1b en diciembre de 2026 y 27.1.1 en marzo de 2027. Comprobar la disponibilidad de la versión correspondiente antes de programar la intervención.

Para Expressway Series y Expressway Select Series, consultar la ficha CSCwx94499. Cisco todavía no ha identificado una versión corregida.

Para Duo Access Gateway, seguir el resultado de la investigación en el boletín del fabricante.

Cisco no ha publicado una mitigación general. Las correcciones y posibles medidas para cada producto se actualizan en la tabla de seguimiento de Cisco.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-126714](https://www.cve.org/CVERecord?id=CVE-2026-126714) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/condicion-de-carrera-en-la-gestion-de-sesiones-php-en-productos-de-cisco).
