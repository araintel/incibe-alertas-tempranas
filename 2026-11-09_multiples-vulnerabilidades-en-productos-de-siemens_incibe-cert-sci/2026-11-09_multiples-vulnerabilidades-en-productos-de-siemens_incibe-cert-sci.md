---
titulo: "[Actualización 09/11/2026] Múltiples vulnerabilidades en productos de Siemens"
slug: "actualizacion-09-11-2026-multiples-vulnerabilidades-en-productos-de-siemens"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-09 00:00:00"
fecha_publicacion_iso: "2026-11-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-818"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-1"
---


**INCIBE-CERT publicó el 9 de noviembre de 2026 el aviso INCIBE-2026-818 de importancia crítica (5 sobre 5).**

## Recursos afectados

Brotli — [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497)

RUGGEDCOM APE1808 con una versión vulnerable de PAN-OS.

[Actualización 09/11/2026]

Common Configurator (CC on IEM) y Common Configurator on Device (CC on Edge), todas las versiones.

Cloud Connector Configurator, versiones anteriores a V1.24.3.

Data Flow Monitoring, versiones anteriores a V3.0.18.

Databus Configurator, versiones anteriores a V4.0.1.

DataXess Configurator, versiones anteriores a V1.5.7.

Edge OPC UA Server Configurator, versiones anteriores a V2.3.10.

Flow Creator Configurator, versiones anteriores a V1.15.1.

Desigo CC family V8 y V9, todas las versiones.

Gridscale X DSA, desde V5.3 hasta antes de V5.4.

Gridscale X PSS®E, versiones anteriores a V36.8.0.

PHP — [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) y [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619)

AMIS TS, blueplanet 360 NX3 M6 WM OD IISX y su variante - S, Energy Engage V2.0SP9 y V3.1SP1, todas las versiones.

Spectrum Power 3 con IHM (NagiosXI) en RHEL 7, afectado por [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619).

Spectrum Power 4 con Nagios, Zabbix, Web Office Portal V3.0, V3.1 o V3.2, o HISViews V1.0.

Spectrum Power 7 con IHM (NagiosXI).

Spectrum Power TG sobre Windows con WebConsole o WebQuery.

Local Monitoring bt-monitoring-vm, versiones anteriores a V20261103.

RUGGEDCOM APE1808 con una versión vulnerable de PAN-OS.

## Descripción

Siemens ha publicado 4 boletines sobre el impacto de 3 vulnerabilidades de severidad crítica en PHP y Brotli que podrían permitir ejecutar código remoto. En Brotli también podrían producirse divulgación de información o denegación de servicio.

## Solución

[Actualización 09/11/2026]

Actualizar a las siguientes versiones o posteriores:

Cloud Connector Configurator: V1.24.3.

Data Flow Monitoring: V3.0.18.

Databus Configurator: V4.0.1.

DataXess Configurator: V1.5.7.

Edge OPC UA Server Configurator: V2.3.10.

Flow Creator Configurator: V1.15.1.

Gridscale X DSA: V5.4.

Gridscale X PSS®E: V36.8.0.

En Desigo CC family V8 y V9, instalar las últimas actualizaciones de seguridad de .NET mediante Windows Update.

Hasta que haya una corrección para Common Configurator, detener CC on Edge. En las instancias con CC on IEM, desinstalar todas las aplicaciones de gestión y proteger IEM mediante un cortafuegos o WAF.

IEM sin aplicaciones de gestión e IEDK no requieren intervención. Siemens ya ha corregido Industrial Edge Hub e Industrial Edge Management Cloud de forma centralizada.

RUGGEDCOM APE1808: actualizar PAN-OS según el boletín de Palo Alto Networks y consultar al soporte de Siemens.

Energy Engage V3.1SP1: actualizar PHP a V8.1.34 release 6.

Spectrum Power 3 y 7: aplicar los parches de PHP de Red Hat para RHEL 7 y RHEL 8/9, respectivamente.

Spectrum Power TG: actualizar PHP a V8.5.12.

Local Monitoring bt-monitoring-vm: actualizar a V20261103 o posterior según las instrucciones de Siemens.

Para AMIS TS, blueplanet y Spectrum Power 4, que todavía carecen de corrección, y Energy Engage V2.0SP9, para el que no está prevista, aplicar las restricciones de acceso de las recomendaciones de seguridad industrial de Siemens.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | SIEMENS |
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | SIEMENS |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-1).
