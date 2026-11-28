---
titulo: "Múltiples vulnerabilidades en productos de Phoenix Contact"
slug: "multiples-vulnerabilidades-en-productos-de-phoenix-contact"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-18 00:00:00"
fecha_publicacion_iso: "2026-11-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Comunicaciones y redes", "Control de acceso", "Cortafuego", "Disponibilidad", "Industria", "Integridad", "PHP", "RCE", "Remoto", "Router", "Sistemas de control industrial", "Vulnerabilidad", "Web", "Wifi"]
cve: ["CVE-2024-3596", "CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-909"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-10"
---


**INCIBE-CERT publicó el 18 de noviembre de 2026 el aviso INCIBE-2026-909 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las versiones indicadas corresponden al firmware del equipo. Los siguientes modelos están afectados por PHP2Shell y BlastRADIUS, salvo los 4 identificados al final como afectados únicamente por BlastRADIUS.

FL NAT y FL SWITCH con versiones anteriores a 3.60:

FL NAT: 2008, 2208 y 2304-2GC-2SFP.

FL SWITCH 20xx y 21xx: 2005, 2008, 2008F, 2016, 2105, 2108 y 2116.

FL SWITCH 22xx: 2204-2TC-2SFX, 2205, 2206-2FX, 2206-2FX SM, 2206-2FX SM ST, 2206-2FX ST, 2206-2SFX, 2206-2SFX PN, 2206C-2FX, 2207-FX, 2207-FX SM, 2208, 2208 PN, 2208C, 2212-2TC-2SFX, 2214-2FX, 2214-2FX SM, 2214-2SFX, 2214-2SFX PN, 2216 y 2216 PN.

FL SWITCH 23xx: 2303-8SP1, 2303-8SP3, 2304-2GC-2SFP, 2306-2SFP, 2306-2SFP PN, 2308, 2308 PN, 2312-2GC-2SFP, 2314-2SFP, 2314-2SFP PN, 2316, 2316 PN y 2316/K1.

FL SWITCH 24xx: 2404-2TC-2SFX, 2406-2SFX, 2406-2SFX PN, 2408, 2408 PN, 2412-2TC-2SFX, 2414-2SFX, 2414-2SFX PN, 2416 y 2416 PN.

FL SWITCH 25xx: 2504-2GC-2SFP, 2506-2SFP, 2506-2SFP PN, 2506-2SFP/K1, 2508, 2508 PN, 2508/K1, 2512-2GC-2SFP, 2514-2SFP, 2514-2SFP PN, 2516 y 2516 PN.

FL SWITCH 26xx y 27xx: 2608, 2608 PN, 2708 y 2708 PN.

FL SWITCH 59xx: 5916-8GC-4SFP+, 5916SFP-8GC-4SFP+, 5924-4GC, 5924-4SFP+ y 5924SFP-4GC.

FL SWITCH TSN: 2312-2GC-2SFP, 2314-2SFP y 2316.

FL WLAN:

1020, 1021, 1022, 1120, 1121 y 1122: versiones anteriores a 26.10.

1100, 1101, 2100 y 2101: versiones hasta la 3.57 incluida.

2330, 2331, 2340 y 2341: versiones anteriores a 26.10. De las vulnerabilidades de este aviso, únicamente les afecta BlastRADIUS.

## Descripción

Phoenix Contact ha publicado 3 vulnerabilidades, 1 de severidad crítica y 2 altas en equipos industriales FL SWITCH, FL NAT y FL WLAN. La vulnerabilidad crítica, conocida como BlastRADIUS, podría permitir obtener acceso administrativo sin autorización. Las otras 2, conocidas como PHP2Shell, podrían permitir ejecutar código con los permisos del servidor web, consultar o modificar información de gestión o interrumpir la interfaz de administración.

## Solución

FL SWITCH y FL NAT: descargar de la ficha del modelo e instalar el firmware 3.60.

FL WLAN 1020, 1021, 1022, 1120, 1121 y 1122: instalar el firmware 26.10 para corregir PHP2Shell y BlastRADIUS.

FL WLAN 2330, 2331, 2340 y 2341: instalar el firmware 26.10 para corregir BlastRADIUS.

FL WLAN 1100, 1101, 2100 y 2101: Phoenix Contact no prevé publicar un parche. Mantener los equipos en redes industriales cerradas, protegidas por un cortafuegos, y restringir el acceso a usuarios de confianza.

Para mitigar específicamente BlastRADIUS, utilizar RADIUS sobre TLS (RadSec) o exigir el atributo Message-Authenticator en todas las solicitudes Access-Request.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2024-3596](https://www.cve.org/CVERecord?id=CVE-2024-3596) | Crítica | No | PHOENIX CONTACT |
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PHOENIX CONTACT |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PHOENIX CONTACT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-10).
