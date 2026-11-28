---
titulo: "Múltiples vulnerabilidades en productos de PEAK-System de HMS Networks"
slug: "multiples-vulnerabilidades-en-productos-de-peak-system-de-hms-networks"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-814"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-peak-system-de-hms-networks"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-814 de importancia crítica (5 sobre 5).**

## Recursos afectados

PCAN-Ethernet Gateway DR FD: versiones de firmware anteriores a 1.3.4.

PCAN-Ethernet Gateway DR:Números de serie de 25000 a 28999 y desde 31000, con firmware 3.x anterior a 3.0.2.

Números de serie de 1 a 24999 y de 29000 a 30999, con firmware 2.x anterior a 2.11.4.

PCAN-Wireless Gateway y PCAN-Wireless Gateway DR: todas las versiones de firmware.

HMS indica que ningún otro producto PEAK-System está afectado.

## Descripción

Ryan A., de Calif, Amy Burnett, de OpenAI Codex Security, y el equipo de Wiz han informado sobre 2 vulnerabilidades de severidad crítica en PHP, conocidas como PHP2Shell. HMS Networks ha confirmado que afectan a la interfaz web de determinados dispositivos PEAK-System y que podrían permitir la ejecución remota de código sin autenticación.

## Solución

Actualizar el firmware de los dispositivos afectados desde la página de descargas de PEAK-System:

PCAN-Ethernet Gateway DR FD: a 1.3.4 o posterior.

PCAN-Ethernet Gateway DR: a 3.0.2 o posterior para los números de serie de 25000 a 28999 y desde 31000; o a 2.11.4 o posterior para los números de serie de 1 a 24999 y de 29000 a 30999.

El número de serie figura en la etiqueta del dispositivo y en su página de configuración. Hasta completar la actualización, restringir el acceso a la interfaz web a redes de confianza y no exponerla a Internet.

PCAN-Wireless Gateway y PCAN-Wireless Gateway DR están descatalogados y no recibirán una actualización. HMS recomienda restringir la interfaz web a equipos de confianza, mantenerlos en una red aislada y no exponerlos a Internet.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PEAK-SYSTEM |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PEAK-SYSTEM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-peak-system-de-hms-networks).
