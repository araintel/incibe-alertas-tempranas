---
titulo: "Múltiples vulnerabilidades en productos de HPE"
slug: "multiples-vulnerabilidades-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Desbordamiento", "Hardware", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-65184", "CVE-2026-97631"]
territorio: "Internacional"
identificador: "INCIBE-2026-999"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-5"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-999 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE 16-port WW Serial Console Server (Q1P52A) y 48-port WW Serial Console Server (Q1P53A) con firmware anterior a 2.32.6.

HPE Superdome Flex 280 Server con versión anterior a 2.18.01 y HPE Superdome Flex Server con versión anterior a 4.18.01.

## Descripción

HD Moore y Tod Beardsley, de runZero, y Alex Matrosov y Dan Holmes-Mitra han informado sobre 2 vulnerabilidades de severidad crítica en componentes de servidores de HPE. Un atacante remoto podría ejecutar órdenes con privilegios elevados en los servidores de consola o ejecutar código durante el arranque por red de los sistemas Superdome Flex.

## Solución

Instalar el firmware 2.32.6 o posterior en los servidores de consola de 16 y 48 puertos, según HPESBHF05202.

Instalar la versión 2.18.01 o posterior en Superdome Flex 280 y 4.18.01 o posterior en Superdome Flex, según HPESBHF05200.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-65184](https://www.cve.org/CVERecord?id=CVE-2026-65184) | Crítica | No | HPE |
| [CVE-2026-97631](https://www.cve.org/CVERecord?id=CVE-2026-97631) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-5).
