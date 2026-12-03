---
titulo: "Múltiples vulnerabilidades en productos de Phoenix Contact"
slug: "multiples-vulnerabilidades-en-productos-de-phoenix-contact"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Disponibilidad", "PHP", "RCE", "Redes", "Router", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-972"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-11"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-972 de importancia crítica (5 sobre 5).**

## Recursos afectados

TC ROUTER 4002T-4G EU (1234352), 4102T-4G EU WLAN (1234353) y 4202T-4G EU WLAN (1234354), con firmware anterior a 5.0.72.105.

FL TIMESERVER NTP (1107132), con firmware anterior a 5.0.71.105.

CLOUD CLIENT 2002T-4G EU (1234355), 2002T-WLAN (1234360) y 2102T-4G EU WLAN (1234357), hasta 4.6.73.105 incluida.

TC EXTENDER 4001 ETH-1S (2702253) y 6004 ETH-2S (2702255), hasta 5.12 incluida.

SCX 2POE 2LX (1108543), 2POE 2T (1108544), 4POE 2LX (1102626) y 4POE 2T (1108542), hasta 1.11 incluida.

## Descripción

Phoenix Contact, en colaboración con CERT@VDE, ha informado sobre 2 vulnerabilidades de severidad crítica en el componente PHP de varios equipos de red industrial. Un atacante remoto sin autenticar podría ejecutar código en un dispositivo afectado, acceder a su información, modificar su configuración o interrumpir su funcionamiento.

## Solución

TC ROUTER 4xxx: actualizar el firmware a 5.0.72.105.

FL TIMESERVER NTP: actualizar el firmware a 5.0.71.105.

Para CLOUD CLIENT, TC EXTENDER y SCX, el boletín no identifica una versión corregida. Mantener los equipos en redes industriales cerradas, protegidas por cortafuegos, y limitar el acceso a usuarios de confianza.

Comprobar la disponibilidad de la actualización en la sección de descargas del modelo correspondiente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PHOENIX CONTACT |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PHOENIX CONTACT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-phoenix-11).
