---
titulo: "Múltiples vulnerabilidades en GitLab"
slug: "multiples-vulnerabilidades-en-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-24 00:00:00"
fecha_publicacion_iso: "2026-09-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Control de acceso", "Divulgación de información", "RCE", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-89078", "CVE-2026-93577"]
territorio: "Internacional"
identificador: "INCIBE-2026-663"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-6"
---


**INCIBE-CERT publicó el 24 de septiembre de 2026 el aviso INCIBE-2026-663 de importancia crítica (5 sobre 5).**

## Recursos afectados

GitLab Community Edition (CE) y Enterprise Edition (EE):

versiones desde la 13.11 hasta la 19.2.6;

versiones 19.3 anteriores a la 19.3.3;

versiones 19.4 anteriores a la 19.4.1.

Las versiones concretas afectadas dependen de cada vulnerabilidad.

## Descripción

Los investigadores joaxcar, ahacker1, rogerace y scyoon, junto con varios miembros del equipo de GitLab, han informado sobre 11 vulnerabilidades: 2 de severidad crítica, 2 de severidad alta, 5 de severidad media y 2 de severidad baja que, en caso de ser explotadas, podrían permitir la ejecución remota de código, Cross-Site Scripting (XSS), el acceso no autorizado a información confidencial o la evasión de controles de seguridad.

## Solución

Actualizar las instalaciones de GitLab a una de las siguientes versiones:

GitLab 19.2.7 o posterior;

GitLab 19.3.3 o posterior;

GitLab 19.4.1 o posterior.

GitLab ya utiliza una versión corregida. Los clientes de GitLab Dedicated no necesitan realizar ninguna acción.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-89078](https://www.cve.org/CVERecord?id=CVE-2026-89078) | Crítica | No | GITLAB |
| [CVE-2026-93577](https://www.cve.org/CVERecord?id=CVE-2026-93577) | Crítica | No | GITLAB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-6).
