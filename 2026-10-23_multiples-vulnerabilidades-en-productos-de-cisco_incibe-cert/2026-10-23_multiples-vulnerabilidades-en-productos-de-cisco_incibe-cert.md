---
titulo: "Múltiples vulnerabilidades en productos de Cisco"
slug: "multiples-vulnerabilidades-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-23 00:00:00"
fecha_publicacion_iso: "2026-10-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Vulnerabilidad"]
cve: ["CVE-2026-20043", "CVE-2026-20236"]
territorio: "Internacional"
identificador: "INCIBE-2026-772"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-19"
---


**INCIBE-CERT publicó el 23 de octubre de 2026 el aviso INCIBE-2026-772 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los siguientes productos que incorporan Snort 3, independientemente de su configuración, en versiones anteriores a las corregidas:

Cisco Cloud-delivered Firewall (CDFW).

Cisco Cyber Vision.

Cisco Meraki MX Security Appliances.

Cisco Secure Access (CSA).

Cisco Secure Firewall Threat Defense (FTD) Software.

Open Source Snort 3.

Unified Threat Defense (UTD) on Cisco IOS XE Software.

## Descripción

Cisco ha publicado 4 vulnerabilidades: 2 de severidad crítica y 2 de severidad alta. En caso de ser explotadas podrían poner en riesgo los sistemas.

## Solución

Actualizar a las versiones corregidas de la rama correspondiente:

Open Source Snort 3: 3.12.4.0.

Cisco Cyber Vision: 5.6.0; las versiones anteriores a 5.6 deben migrar a una versión corregida.

FTD: 7.0.10, 7.2.12, 7.4.8, 7.6.6, 7.7.13, 10.0.2 o 10.1.0, según la rama.

UTD sobre IOS XE: 17.12.8, 17.15.6, 17.18.5, 26.1.2 o 26.2.1, con la imagen UTD correspondiente indicada en el boletín.

Cisco ha actualizado CDFW y CSA automáticamente. Los dispositivos Meraki conectados a Dashboard también han recibido automáticamente el paquete corregido.

Consultar las condiciones de actualización en el boletín del fabricante. No existen soluciones alternativas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-20043](https://www.cve.org/CVERecord?id=CVE-2026-20043) | Crítica | No | CISCO |
| [CVE-2026-20236](https://www.cve.org/CVERecord?id=CVE-2026-20236) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-19).
