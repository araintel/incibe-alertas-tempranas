---
titulo: "[Actualización 26/11/2026] Múltiples vulnerabilidades en productos de Cisco"
slug: "actualizacion-26-11-2026-multiples-vulnerabilidades-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Código arbitrario", "Comunicaciones y redes", "Correo electrónico", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "DNS", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-113425", "CVE-2026-121810", "CVE-2026-123007", "CVE-2026-123633", "CVE-2026-123634"]
territorio: "Internacional"
identificador: "INCIBE-2026-936"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-20"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-936 de importancia crítica (5 sobre 5).**

## Recursos afectados

Identity Services Engine (ISE), únicamente la versión 3.5.

UCS Director, AI PODs for Collaboration, Smart PHY, Smart Software Manager On-Prem, NextFusion Platform, Unified Contact Center Express e Intersight Virtual Appliance.

Intersight, Vulnerability Management (anteriormente Kenna.VM), Webex Assistant for Meetings, CX GC AIOps, CX SmartLog y Finesse.

[Actualización 24/11/2026]

Cisco confirma la afectación de los conmutadores Nexus 3000 y Nexus 9000 que ejecutan NX-OS en modo autónomo, así como de Cisco Unified Intelligence Center. Los Nexus 9000 en modo ACI figuran como no afectados.

Cisco investiga los conmutadores multicapa MDS 9000 y los Nexus 7000. IOS XE Software e IOS XR Software continúan en investigación.

## Descripción

Xint.io, junto con otros investigadores, ha informado sobre 5 vulnerabilidades de severidad crítica en NGINX. Cisco ha confirmado que varios de sus productos y servicios incorporan el componente afectado. Según las funciones habilitadas, un atacante remoto sin autenticar podría interrumpir el servicio o ejecutar código con los permisos del proceso de NGINX. Cisco conoce la existencia de pruebas de concepto públicas y señala que no tiene constancia de uso malicioso.

[Actualización 24/11/2026]

Cisco ha rebajado de crítica a alta la valoración de impacto de su boletín. Los 5 CVE conservan la calificación crítica de F5 para el componente NGINX. Según las funciones habilitadas, un atacante remoto podría interrumpir el servicio o ejecutar código con los permisos del proceso afectado.

Cisco conoce la existencia de pruebas de concepto públicas y continúa sin tener constancia de uso malicioso en sus productos.

## Solución

Consultar la tabla de productos de Cisco y la ficha de seguimiento del producto instalado. Cisco no ha publicado una mitigación común. Las fechas siguientes son estimaciones del fabricante:

Noviembre de 2026: Vulnerability Management 1.30.7 y Webex Assistant for Meetings 1.15.16.

Diciembre de 2026: ISE 3.5 Patch 5, AI PODs for Collaboration 1.0.3, Intersight Virtual Appliance 1.1.9-0, Intersight 1.30.7 y 1.31.f, CX GC AIOps 1.1 y CX SmartLog 1.2.

Febrero de 2027: Smart Software Manager On-Prem 10-202701. Marzo de 2027: Smart PHY 27.1.0.

Para UCS Director y NextFusion Platform, Cisco todavía no identifica una versión corregida.

[Actualización 24/11/2026]

Nexus 3000 y Nexus 9000 con NX-OS en modo autónomo: Cisco prevé la corrección en 10.7.1F para diciembre de 2026.

Finesse: la versión prevista es 15.0 SU3. Cisco no ha confirmado la fecha.

Unified Intelligence Center: la versión prevista es 15.0(1)SU3, sin fecha confirmada.

Unified Contact Center Express: la ficha de seguimiento vigente es CSCwx92362. La versión corregida sigue pendiente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425) | Crítica | No | CISCO |
| [CVE-2026-121810](https://www.cve.org/CVERecord?id=CVE-2026-121810) | Crítica | No | CISCO |
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | CISCO |
| [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) | Crítica | No | CISCO |
| [CVE-2026-123634](https://www.cve.org/CVERecord?id=CVE-2026-123634) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-20).
