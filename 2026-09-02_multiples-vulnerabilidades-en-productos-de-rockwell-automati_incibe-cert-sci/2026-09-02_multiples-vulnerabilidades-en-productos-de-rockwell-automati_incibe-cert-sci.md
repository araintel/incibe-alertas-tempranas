---
titulo: "Múltiples vulnerabilidades en productos de Rockwell Automation"
slug: "multiples-vulnerabilidades-en-productos-de-rockwell-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-02 00:00:00"
fecha_publicacion_iso: "2026-09-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Escalada de privilegios", "Infraestructura crítica", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2021-42260", "CVE-2025-12768", "CVE-2026-12661", "CVE-2026-12663", "CVE-2026-16675", "CVE-2026-19471", "CVE-2026-19472", "CVE-2026-84235", "CVE-2026-9621", "CVE-2026-9622", "CVE-2026-9624", "CVE-2026-9625", "CVE-2026-9633", "CVE-2026-9634", "CVE-2026-9637"]
territorio: "Internacional"
identificador: "INCIBE-2026-598"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-14"
---


**INCIBE-CERT publicó el 2 de septiembre de 2026 el aviso INCIBE-2026-598 de importancia alta (4 sobre 5).**

## Recursos afectados

RSLinx® Clásico, versión 4.50 y anteriores ([CVE-2026-9621](https://www.cve.org/CVERecord?id=CVE-2026-9621), [CVE-2026-9622](https://www.cve.org/CVERecord?id=CVE-2026-9622), [CVE-2026-9624](https://www.cve.org/CVERecord?id=CVE-2026-9624), [CVE-2026-9625](https://www.cve.org/CVERecord?id=CVE-2026-9625));

ArmorStart® LT, versión 2.001 y anteriores ([CVE-2026-19471](https://www.cve.org/CVERecord?id=CVE-2026-19471) y [CVE-2026-19472](https://www.cve.org/CVERecord?id=CVE-2026-19472));

ControlFLASH™, versión 15.07 y anteriores ([CVE-2026-12663](https://www.cve.org/CVERecord?id=CVE-2026-12663));

ControlLogix® 5580 y 5380, V33 y anteriores, V34.011-V34.014, V35.011-V35.013, V36.011-V36.012 ([CVE-2026-9637](https://www.cve.org/CVERecord?id=CVE-2026-9637));

Redundancy Module Configuration Tool versiones desde la 9.00.00 hasta la 10.00.00 ([CVE-2026-9633](https://www.cve.org/CVERecord?id=CVE-2026-9633) y [CVE-2026-9634](https://www.cve.org/CVERecord?id=CVE-2026-9634));

FactoryTalk® Activation Manager, versión 5.02 y anteriores ([CVE-2026-16675](https://www.cve.org/CVERecord?id=CVE-2026-16675));

Historian ME (1756-HIST2G Series B & C), Series C:7.101 y Series B:5.202 ([CVE-2025-12768](https://www.cve.org/CVERecord?id=CVE-2025-12768) y [CVE-2026-12661](https://www.cve.org/CVERecord?id=CVE-2026-12661));

ControlLogix® 5580, 5380 y 5480: Versiones anteriores a la 36.013, 35.014, 34.015 ([CVE-2021-42260](https://www.cve.org/CVERecord?id=CVE-2021-42260));

1756-ENBT Module, todas las versiones ([CVE-2026-84235](https://www.cve.org/CVERecord?id=CVE-2026-84235)).

## Descripción

Rockwell Automation ha publicado 9 notas de seguridad con un total de 14 vulnerabilidades: 2 de severidad crítica, 10 de severidad alta, 1 de severidad media y 1 baja, que en caso de ser explotadas podrían provocar una denegación de servicio, una escalada de privilegios o una ejecución remota de código.

Alguna de ellas afecta a productos de terceros por lo que no se describirán en este aviso. Pero para más información se puede consultar su aviso oficial enlazado en referencias.

## Solución

Actualizar a las siguientes versiones:

RSLinx® Clásico: V4.60;

ArmorStart® LT: v2.002;

ControlFLASH™: 15.08;

ControlLogix®: V37.011, 36.013, 35.014, 34.015;

Redundancy Module Configuration Tool: 10.01.00;

FactoryTalk® Activation Manager: V5.03;

Historian ME (1756-HIST2G Series B & C): Series C: 7.102 y Series B: 5.203;

ControlLogix®: versión 37.011 y posteriores, versión 36.013 y posteriores, versión 35.014 y posteriores, versión 34.015 y posteriores;

1756-ENBT Module, 1756-EN2T o 1756-EN4TR.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-9621](https://www.cve.org/CVERecord?id=CVE-2026-9621) | Crítica | No | Rockwell Automation |
| [CVE-2026-9622](https://www.cve.org/CVERecord?id=CVE-2026-9622) | Crítica | No | Rockwell Automation |
| [CVE-2026-9624](https://www.cve.org/CVERecord?id=CVE-2026-9624) | Alta | No | Rockwell Automation |
| [CVE-2026-9625](https://www.cve.org/CVERecord?id=CVE-2026-9625) | Alta | No | Rockwell Automation |
| [CVE-2026-19472](https://www.cve.org/CVERecord?id=CVE-2026-19472) | Alta | No | Rockwell Automation |
| [CVE-2026-12663](https://www.cve.org/CVERecord?id=CVE-2026-12663) | Alta | No | Rockwell Automation |
| [CVE-2026-9637](https://www.cve.org/CVERecord?id=CVE-2026-9637) | Alta | No | Rockwell Automation |
| [CVE-2026-9633](https://www.cve.org/CVERecord?id=CVE-2026-9633) | Alta | No | Rockwell Automation |
| [CVE-2026-16675](https://www.cve.org/CVERecord?id=CVE-2026-16675) | Alta | No | Rockwell Automation |
| [CVE-2025-12768](https://www.cve.org/CVERecord?id=CVE-2025-12768) | Alta | No | Rockwell Automation |
| [CVE-2021-42260](https://www.cve.org/CVERecord?id=CVE-2021-42260) | Alta | No | Rockwell Automation |
| [CVE-2026-84235](https://www.cve.org/CVERecord?id=CVE-2026-84235) | Alta | No | Rockwell Automation |
| [CVE-2026-19471](https://www.cve.org/CVERecord?id=CVE-2026-19471) | Media | No | Rockwell Automation |
| [CVE-2026-12661](https://www.cve.org/CVERecord?id=CVE-2026-12661) | Baja | No | Rockwell Automation |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-14).
