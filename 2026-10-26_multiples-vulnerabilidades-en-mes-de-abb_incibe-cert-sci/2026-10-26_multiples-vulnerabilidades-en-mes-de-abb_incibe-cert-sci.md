---
titulo: "Múltiples vulnerabilidades en MES de ABB"
slug: "multiples-vulnerabilidades-en-mes-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-780"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-mes-de-abb"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-780 de importancia crítica (5 sobre 5).**

## Recursos afectados

Entregas de ABB Manufacturing Execution System (MES) que incluyan DokuWiki y utilicen una versión vulnerable de PHP. La afectación no depende de una versión concreta de MES.

## Descripción

ABB ha publicado un aviso sobre dos vulnerabilidades de severidad crítica de PHP que afectan a las instalaciones MES con DokuWiki y podrían permitir a un atacante remoto no autenticado ejecutar código arbitrario en el servidor.

## Solución

Actualizar los paquetes PHP del sistema operativo de los servidores DokuWiki a la versión corregida correspondiente a su rama: 8.2.35, 8.3.36, 8.4.27 o 8.5.12.

ABB recomienda actualizar únicamente los paquetes PHP, conservando la instalación de DokuWiki.

Mientras no se apliquen los parches, la alternativa temporal indicada por el fabricante es apagar los servidores DokuWiki afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | ABB |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-mes-de-abb).
