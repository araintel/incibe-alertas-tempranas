---
titulo: "Múltiples vulnerabilidades en OCTO Image Server de Mettler Toledo"
slug: "multiples-vulnerabilidades-en-octo-image-server-de-mettler-toledo"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-29 00:00:00"
fecha_publicacion_iso: "2026-10-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "RCE", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-803"
importancia: ""
importancia_nivel: 0
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-octo-image-server-de-mettler-toledo"
---


**INCIBE-CERT publicó el 29 de octubre de 2026 el aviso INCIBE-2026-803.**

## Recursos afectados

OCTO Image Server, versiones 5.0.10 y anteriores, que utilicen PHP desde la versión 8.2.0 hasta la 8.2.34, ambas incluidas.

## Descripción

Ryan A., de Calif, Amy Burnett, de OpenAI Codex Security, y el equipo de Wiz en colaboración con CERT@VDE, han informado sobre vulnerabilidades en PHP. Mettler Toledo ha confirmado que 2 de ellas, de severidad crítica y conocidas como PHP2Shell, afectan a OCTO Image Server y podrían permitir la ejecución remota de código.

## Solución

Actualizar el componente PHP de OCTO Image Server a la versión 8.2.35, siguiendo el boletín del fabricante.

El producto está destinado a redes internas y no debe exponerse directamente a Internet.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | METTLER TOLEDO |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | METTLER TOLEDO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-octo-image-server-de-mettler-toledo).
