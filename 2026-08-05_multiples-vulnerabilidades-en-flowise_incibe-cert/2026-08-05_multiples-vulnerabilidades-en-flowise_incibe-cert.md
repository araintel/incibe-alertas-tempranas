---
titulo: "Múltiples vulnerabilidades en Flowise"
slug: "multiples-vulnerabilidades-en-flowise"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-05 00:00:00"
fecha_publicacion_iso: "2026-08-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Aviso", "Código arbitrario", "Explotación", "Inyección", "Lista negra", "RCE", "Virtualización"]
cve: ["CVE-2026-69251", "CVE-2026-69253", "CVE-2026-69254", "CVE-2026-69255", "CVE-2026-69256", "CVE-2026-69259", "CVE-2026-69264", "CVE-2026-70470", "CVE-2026-70477", "CVE-2026-70478"]
territorio: "Internacional"
identificador: "INCIBE-2026-532"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-flowise"
---


**INCIBE-CERT publicó el 5 de agosto de 2026 el aviso INCIBE-2026-532 de importancia crítica (5 sobre 5).**

## Recursos afectados

Flowise versiones 3.1.2 y anteriores;

flowise-components versiones 3.1.2 y anteriores, según la vulnerabilidad.

## Descripción

Flowise ha publicado 10 vulnerabilidades de severidad crítica que, en caso de ser explotadas, podrían permitir a un atacante la ejecución de código arbitrario, la lectura de información sensible, el robo de credenciales, la evasión del aislamiento (sandbox excape), la escalada de privilegios o el compromiso completo del servidor que aloja Flowise.

## Solución

Flowise ha corregido estas vulnerabilidades en la versión 3.1.3. Se recomienda actualizar Flowise y flowise-components a dicha versión o una posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-69251](https://www.cve.org/CVERecord?id=CVE-2026-69251) | Crítica | No | Flowise |
| [CVE-2026-69253](https://www.cve.org/CVERecord?id=CVE-2026-69253) | Crítica | No | Flowise |
| [CVE-2026-69254](https://www.cve.org/CVERecord?id=CVE-2026-69254) | Crítica | No | Flowise |
| [CVE-2026-69255](https://www.cve.org/CVERecord?id=CVE-2026-69255) | Crítica | Si | Flowise |
| [CVE-2026-69256](https://www.cve.org/CVERecord?id=CVE-2026-69256) | Crítica | No | Flowise |
| [CVE-2026-69259](https://www.cve.org/CVERecord?id=CVE-2026-69259) | Crítica | No | Flowise |
| [CVE-2026-70470](https://www.cve.org/CVERecord?id=CVE-2026-70470) | Crítica | No | Flowise |
| [CVE-2026-69264](https://www.cve.org/CVERecord?id=CVE-2026-69264) | Crítica | No | Flowise |
| [CVE-2026-70477](https://www.cve.org/CVERecord?id=CVE-2026-70477) | Crítica | No | Flowise |
| [CVE-2026-70478](https://www.cve.org/CVERecord?id=CVE-2026-70478) | Crítica | No | Flowise |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-flowise).
