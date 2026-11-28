---
titulo: "Múltiples vulnerabilidades en Pipeline Integrity Monitor de AVEVA"
slug: "multiples-vulnerabilidades-en-pipeline-integrity-monitor-de-aveva"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-09 00:00:00"
fecha_publicacion_iso: "2026-09-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Cifrado", "Escalada de privilegios", "Ingeniería social", "Vulnerabilidad"]
cve: ["CVE-2026-81821", "CVE-2026-81822", "CVE-2026-81823", "CVE-2026-81824"]
territorio: "Internacional"
identificador: "INCIBE-2026-614"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-pipeline-integrity-monitor-de-aveva"
---


**INCIBE-CERT publicó el 9 de septiembre de 2026 el aviso INCIBE-2026-614 de importancia alta (4 sobre 5).**

## Recursos afectados

AVEVA Pipeline Integrity Monitor 2025 SP1 P1 (build 7.1.9580.8513) y todas sus versiones anteriores.

## Descripción

AVEVA ha publicado 4 vulnerabilidades: 2 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir a un atacante acceder a información sensible, escalar privilegios o ejecutar comandos de JavaScript en el contexto del navegador de la víctima.

## Solución

AVEVA recomienda para las versión afectada:

Actualizar a AVEVA Pipeline Integrity Monitor 2025 SP1 P2 y migrar los archivos de proyecto antiguos.

En el caso de los archivos de proyecto que no se puedan migrar, evaluar el riesgo de una posible filtración de contraseñas a partir de dichos archivos e implementar controles de acceso de lectura más estrictos para proteger estos archivos inseguros.

Exigir a los usuarios de PIMBoards de AVEVA Pipeline Integrity Monitor que cambien sus contraseñas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-81821](https://www.cve.org/CVERecord?id=CVE-2026-81821) | Alta | No | AVEVA |
| [CVE-2026-81822](https://www.cve.org/CVERecord?id=CVE-2026-81822) | Alta | No | AVEVA |
| [CVE-2026-81823](https://www.cve.org/CVERecord?id=CVE-2026-81823) | Media | No | AVEVA |
| [CVE-2026-81824](https://www.cve.org/CVERecord?id=CVE-2026-81824) | Media | No | AVEVA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-pipeline-integrity-monitor-de-aveva).
