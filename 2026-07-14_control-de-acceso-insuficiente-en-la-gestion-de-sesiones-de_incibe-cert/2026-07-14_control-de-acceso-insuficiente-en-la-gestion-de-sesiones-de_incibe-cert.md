---
titulo: "Control de acceso insuficiente en la gestión de sesiones de Sesame Time"
slug: "control-de-acceso-insuficiente-en-la-gestion-de-sesiones-de-sesame-time"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-14 00:00:00"
fecha_publicacion_iso: "2026-07-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Control de acceso", "Recursos humanos", "Vulnerabilidad"]
cve: ["CVE-2026-15389"]
territorio: "Internacional"
identificador: "INCIBE-2026-487"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/control-de-acceso-insuficiente-en-la-gestion-de-sesiones-de-sesame-time"
---


**INCIBE-CERT publicó el 14 de julio de 2026 el aviso INCIBE-2026-487 de importancia alta (4 sobre 5).**

## Recursos afectados

Los siguientes endopoints de la aplicación web Sesame Time están afectados:

api/v3/security/login (creación de USID);

/api/v3/security/me (exposición de datos según USID);

otros endpoints privados como /private/notification/v1/ (aceptan USID).

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a la aplicación web de Sesame Time, un software de gestión de recursos humanos y control horario. La vulnerabilidad ha sido descubierta por Miguel Jiménez Cámara.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE:

[CVE-2026-15389](https://www.cve.org/CVERecord?id=CVE-2026-15389): CVSS v4.0: 8.7 | CVSS AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N | CWE-639

## Solución

La vulnerabilidad ha sido solucionada por el equipo de Sesame Time en la última versión disponible.

La actualización incorpora mejoras en el mecanismo de autenticación y refuerza las validaciones de autorización en el servidor para garantizar que cada sesión únicamente pueda acceder a la información asociada al usuario autenticado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-15389](https://www.cve.org/CVERecord?id=CVE-2026-15389) | Alta | No | Sesame |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/control-de-acceso-insuficiente-en-la-gestion-de-sesiones-de-sesame-time).
