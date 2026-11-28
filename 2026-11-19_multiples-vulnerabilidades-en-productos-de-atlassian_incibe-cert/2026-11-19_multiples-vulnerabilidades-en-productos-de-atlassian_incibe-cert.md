---
titulo: "Múltiples vulnerabilidades en productos de Atlassian"
slug: "multiples-vulnerabilidades-en-productos-de-atlassian"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Escalada de privilegios", "Librerías de Software", "Path Traversal", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-101296", "CVE-2026-101356", "CVE-2026-103119", "CVE-2026-110879", "CVE-2026-47884", "CVE-2026-47890", "CVE-2026-4800", "CVE-2026-59083", "CVE-2026-59084", "CVE-2026-59283", "CVE-2026-59313", "CVE-2026-65905", "CVE-2026-71290", "CVE-2026-75595", "CVE-2026-76183", "CVE-2026-86248", "CVE-2026-86350", "CVE-2026-91403"]
territorio: "Internacional"
identificador: "INCIBE-2026-919"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-atlassian-2"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-919 de importancia crítica (5 sobre 5).**

## Recursos afectados

Bamboo Data Center y Server: 12.1.0–12.1.12, 12.0.0–12.0.2, 11.0.0–11.0.8, 10.2.0–10.2.24 y 10.1.0–10.1.1.

Bitbucket Data Center y Server: 10.5.0–10.5.1, 10.4.1–10.4.3, 10.3.0–10.3.2, 10.2.0–10.2.8, 10.1.1–10.1.5, 10.0.0–10.0.2, 9.6.0–9.6.5, 9.5.0–9.5.2, 9.4.0–9.4.26 y 9.3.2.

Confluence Data Center y Server: 11.0.0, 10.2.0–10.2.19, 10.1.0–10.1.2, 10.0.2–10.0.3, 9.5.1–9.5.4, 9.4.0–9.4.1, 9.3.1–9.3.2, 9.2.0–9.2.26, 8.5.18–8.5.31 y 7.19.30.

Crowd Data Center y Server: 7.2.0–7.2.4, 7.1.0–7.1.7, 7.0.0–7.0.3, 6.3.0–6.3.7, 6.2.0–6.2.6 y 6.1.2–6.1.7.

Fisheye y Crucible: 4.9.0–4.9.15.

Jira Data Center y Server: 11.3.0–11.3.12, 11.2.0–11.2.1, 11.1.0–11.1.1, 11.0.0–11.0.1, 10.7.1–10.7.4, 10.6.0–10.6.1, 10.5.0–10.5.1, 10.4.0–10.4.1, 10.3.0–10.3.26, 10.2.0–10.2.1, 9.12.16–9.12.42 y 9.4.29–9.4.30.

Jira Service Management Data Center y Server: 11.3.0–11.3.12, 11.2.0–11.2.1, 11.1.0–11.1.1, 11.0.0–11.0.1, 10.7.1–10.7.4, 10.6.0–10.6.1, 10.5.0–10.5.1, 10.4.0–10.4.1, 10.3.0–10.3.26 y 10.2.0–10.2.1.

## Descripción

Atlassian ha publicado 318 combinaciones de producto y vulnerabilidad, correspondientes a 143 CVE distintos. De las 318 entradas, 266 son de severidad alta y 52 corresponden a dependencias críticas cuyo riesgo es inferior en la integración de Atlassian. Según el producto y el componente, su explotación podría permitir ejecutar código, leer o modificar archivos sin autorización, elevar privilegios o interrumpir el servicio.

## Solución

Instalar la versión corregida que corresponda al producto y a la rama desplegada:

Bamboo: 12.1.13 LTS (recomendada), 13.0.1 o 10.2.26 LTS.

Bitbucket: 10.2.9 LTS (recomendada), 10.5.2 o 9.4.27 LTS.

Confluence: 10.2.20 LTS (recomendada), 11.0.1 o las versiones 9.2.27 y 9.2.28 LTS.

Crowd: 7.2.6.

Fisheye y Crucible: 4.9.16.

Jira y Jira Service Management: 11.3.13 LTS o 10.3.27 LTS.

Las versiones corregidas de Bamboo, Bitbucket, Confluence, Crowd, Jira y Jira Service Management corresponden a Data Center. Para las antiguas ediciones Server debe planificarse la migración a una edición con soporte.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-4800](https://www.cve.org/CVERecord?id=CVE-2026-4800) | Crítica | No | ATLASSIAN |
| [CVE-2026-47884](https://www.cve.org/CVERecord?id=CVE-2026-47884) | Crítica | No | ATLASSIAN |
| [CVE-2026-47890](https://www.cve.org/CVERecord?id=CVE-2026-47890) | Crítica | No | ATLASSIAN |
| [CVE-2026-59313](https://www.cve.org/CVERecord?id=CVE-2026-59313) | Crítica | No | ATLASSIAN |
| [CVE-2026-65905](https://www.cve.org/CVERecord?id=CVE-2026-65905) | Crítica | No | ATLASSIAN |
| [CVE-2026-76183](https://www.cve.org/CVERecord?id=CVE-2026-76183) | Crítica | No | ATLASSIAN |
| [CVE-2026-86248](https://www.cve.org/CVERecord?id=CVE-2026-86248) | Crítica | No | ATLASSIAN |
| [CVE-2026-110879](https://www.cve.org/CVERecord?id=CVE-2026-110879) | Crítica | No | ATLASSIAN |
| [CVE-2026-59083](https://www.cve.org/CVERecord?id=CVE-2026-59083) | Crítica | No | ATLASSIAN |
| [CVE-2026-59084](https://www.cve.org/CVERecord?id=CVE-2026-59084) | Crítica | No | ATLASSIAN |
| [CVE-2026-59283](https://www.cve.org/CVERecord?id=CVE-2026-59283) | Crítica | No | ATLASSIAN |
| [CVE-2026-71290](https://www.cve.org/CVERecord?id=CVE-2026-71290) | Crítica | No | ATLASSIAN |
| [CVE-2026-75595](https://www.cve.org/CVERecord?id=CVE-2026-75595) | Crítica | No | ATLASSIAN |
| [CVE-2026-86350](https://www.cve.org/CVERecord?id=CVE-2026-86350) | Crítica | No | ATLASSIAN |
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | ATLASSIAN |
| [CVE-2026-101296](https://www.cve.org/CVERecord?id=CVE-2026-101296) | Crítica | No | ATLASSIAN |
| [CVE-2026-101356](https://www.cve.org/CVERecord?id=CVE-2026-101356) | Crítica | No | ATLASSIAN |
| [CVE-2026-103119](https://www.cve.org/CVERecord?id=CVE-2026-103119) | Crítica | No | ATLASSIAN |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-atlassian-2).
