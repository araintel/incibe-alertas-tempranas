---
titulo: "Múltiples vulnerabilidades en productos de GitLab"
slug: "multiples-vulnerabilidades-en-productos-de-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-13 00:00:00"
fecha_publicacion_iso: "2026-10-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Control de acceso", "Desbordamiento", "Divulgación de información", "RCE", "SSRF", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-97229"]
territorio: "Internacional"
identificador: "INCIBE-2026-730"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-gitlab"
---


**INCIBE-CERT publicó el 13 de octubre de 2026 el aviso INCIBE-2026-730 de importancia crítica (5 sobre 5).**

## Recursos afectados

Para la vulnerabilidad crítica:

GitLab Community Edition y Enterprise Edition 19.2, versiones anteriores a 19.2.8;

GitLab Community Edition y Enterprise Edition 19.3, versiones anteriores a 19.3.5;

GitLab Community Edition y Enterprise Edition 19.4, versiones anteriores a 19.4.2.

## Descripción

Distintos investigadores y miembros del equipo interno de GitLab han informado sobre 24 vulnerabilidades: una de severidad crítica, 5 de severidad alta, 14 de severidad media y 4 de severidad baja que, en caso de ser explotadas, podrían permitir la ejecución remota de código, eludir controles de autorización, acceder a información confidencial, ejecutar código JavaScript en el navegador de otros usuarios o realizar ataques Server-Side Request Forgery (SSRF).

## Solución

Actualizar GitLab Community Edition o Enterprise Edition a una de las siguientes versiones:

19.4.2;

19.3.5;

19.2.8.

GitLab.com ya utiliza una versión corregida. Los clientes de GitLab Dedicated no tienen que realizar ninguna acción.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-97229](https://www.cve.org/CVERecord?id=CVE-2026-97229) | Crítica | No | GITLAB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-gitlab).
