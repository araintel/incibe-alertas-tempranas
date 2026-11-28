---
titulo: "Múltiples vulnerabilidades en GitLab"
slug: "multiples-vulnerabilidades-en-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-18 00:00:00"
fecha_publicacion_iso: "2026-08-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Aviso", "Código arbitrario", "Disponibilidad", "Integridad", "Inyección"]
cve: ["CVE-2026-19478", "CVE-2026-19650"]
territorio: "Internacional"
identificador: "INCIBE-2026-563"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-5"
---


**INCIBE-CERT publicó el 18 de agosto de 2026 el aviso INCIBE-2026-563 de importancia crítica (5 sobre 5).**

## Recursos afectados

GitLab Community Edition (CE) y Enterprise Edition (EE):

Versiones 18.2 anteriores a 18.11.11;

Versiones 19.0 anteriores a 19.0.8;

Versiones 19.1 anteriores a 19.1.6;

Versiones 19.2 anteriores a 19.2.4.

## Descripción

GitLab ha publicado 2 vulnerabilidades: 1 de severidad crítica y 1 de severidad alta, que afectan a Gitlab Community Edition (CE) y Enterprise Edition (EE). Su explotación podría permitir a un atacante no autenticado modificar o eliminar proyectos públicos y datos de usuarios mediante una directiva GraphQL, así como ejecutar mutaciones mediante peticiones GET debido a una validación de solicitud incorrecta en el manejo de consultas multiplexadas de GraphQL.

## Solución

Gitlab ha corregido estas vulnerabilidades en las siguientes versiones:

GitLab 18.11.11;

GitLab 19.0.8;

GitLab 19.1.6;

GitLab 19.2.4.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-19478](https://www.cve.org/CVERecord?id=CVE-2026-19478) | Crítica | No | GitLab |
| [CVE-2026-19650](https://www.cve.org/CVERecord?id=CVE-2026-19650) | Alta | No | GitLab |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-5).
