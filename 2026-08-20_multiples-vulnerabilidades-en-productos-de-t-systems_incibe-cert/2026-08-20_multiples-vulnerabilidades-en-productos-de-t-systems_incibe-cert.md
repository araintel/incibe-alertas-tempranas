---
titulo: "Múltiples vulnerabilidades en productos de T-Systems"
slug: "multiples-vulnerabilidades-en-productos-de-t-systems"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-20 00:00:00"
fecha_publicacion_iso: "2026-08-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "Administración pública", "CNA", "Confidencialidad", "Inyección", "Suplantación", "XSS"]
cve: ["CVE-2026-18224", "CVE-2026-18225", "CVE-2026-18226", "CVE-2026-18227"]
territorio: "Internacional"
identificador: "INCIBE-2026-569"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-t-systems"
---


**INCIBE-CERT publicó el 20 de agosto de 2026 el aviso INCIBE-2026-569 de importancia alta (4 sobre 5).**

## Recursos afectados

Los siguientes productos de la suite TAO 2.0, en sus versiones anteriores a la 2602.00, están afectados:

Conecta: versiones anteriores a 2605.0.0;

STA: versiones anteriores a 2605.0.0 y 2605.0.1.

## Descripción

INCIBE ha coordinado la publicación de 4 vulnerabilidades: 2 de severidad alta y 2 de severidad media, que afectan a varios productos de la suite TAO 2.0, una plataforma de gestión para la administración pública. Las vulnerabilidades han sido descubiertas por el equipo interno de seguridad de T-Systems.

A estas vulnerabilidades se les han asignado los siguientes códigos, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE de cada vulnerabilidad:

[CVE-2026-18225](https://www.cve.org/CVERecord?id=CVE-2026-18225): CVSS v4.0: 8.7 | CVSS AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N | CWE-611

[CVE-2026-18227](https://www.cve.org/CVERecord?id=CVE-2026-18227): CVSS v4.0: 8.2 | CVSS AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N | CWE-287

[CVE-2026-18226](https://www.cve.org/CVERecord?id=CVE-2026-18226): CVSS v4.0: 5.3 | CVSS AV:N/AC:L/AT:P/PR:N/UI:A/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N | CWE-384

[CVE-2026-18224](https://www.cve.org/CVERecord?id=CVE-2026-18224): CVSS v4.0: 5.1 | CVSS AV:N/AC:L/AT:N/PR:L/UI:A/VC:N/VI:N/VA:N/SC:L/SI:L/SA:N | CWE-79

## Solución

Las vulnerabilidades anteriormente descritas han sido corregidas en la versión 2605.0.0 de Conecta y en la versión 2605.0.1 de STA. La recomendación general es actualizar a dicha versión o a cualquier versión posterior que incorpore estas correcciones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-18225](https://www.cve.org/CVERecord?id=CVE-2026-18225) | Alta | No | T-Systems |
| [CVE-2026-18227](https://www.cve.org/CVERecord?id=CVE-2026-18227) | Alta | No | T-Systems |
| [CVE-2026-18226](https://www.cve.org/CVERecord?id=CVE-2026-18226) | Media | No | T-Systems |
| [CVE-2026-18224](https://www.cve.org/CVERecord?id=CVE-2026-18224) | Media | No | T-Systems |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-t-systems).
