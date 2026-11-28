---
titulo: "Múltiples vulnerabilidades en productos de Phoenix Contact"
slug: "multiples-vulnerabilidades-en-productos-de-phoenix-contact"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-05 00:00:00"
fecha_publicacion_iso: "2026-11-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-838"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-contact-9"
---


**INCIBE-CERT publicó el 5 de noviembre de 2026 el aviso INCIBE-2026-838 de importancia crítica (5 sobre 5).**

## Recursos afectados

FL WLAN 1x2x/23xx.

FL SWITCH 2xxx.

FL NAT 2xxx.

FL SWITCH TSN 23xx.

FL SWITCH 59xx.

TC ROUTER 4xxx.

FL TIMESERVER NTP.

FL WLAN 11xx/21xx.

TC EXTENDER x00x.

SCX xPOE.

## Descripción

Phoenix Contact ha publicado información sobre el impacto de 2 vulnerabilidades de severidad crítica de PHP, conocidas como PHP2Shell, en varias familias de productos. En determinadas condiciones, un atacante sin autenticar podría ejecutar código en los dispositivos afectados.

## Solución

Restringir el acceso de red a las conexiones necesarias para el funcionamiento de los equipos, impedir su exposición directa a redes públicas o no confiables y aplicar segmentación, cortafuegos y restricciones de acceso.

El comunicado de Phoenix Contact prevé las siguientes correcciones, todavía futuras a fecha de este aviso:

18/11/2026: FL WLAN 1x2x/23xx, versión 26.10.

18/11/2026: FL SWITCH 2xxx, FL NAT 2xxx, FL SWITCH TSN 23xx y FL SWITCH 59xx, versión 3.60.

02/12/2026: TC ROUTER 4xxx, versión 5.0.72.105.

02/12/2026: FL TIMESERVER NTP, versión 5.0.71.105.

Para FL WLAN 11xx/21xx, TC EXTENDER x00x y SCX xPOE no hay una corrección planificada. Mantener las medidas de protección indicadas por el fabricante y revisar sus comunicaciones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PHOENIX CONTACT |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PHOENIX CONTACT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-contact-9).
