---
titulo: "Múltiples vulnerabilidades en D-ESI 100 de DURAG"
slug: "multiples-vulnerabilidades-en-d-esi-100-de-durag"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-17 00:00:00"
fecha_publicacion_iso: "2026-11-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Desbordamiento", "Disponibilidad", "Librerías de Software", "PHP", "RCE", "Remoto", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-901"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-d-esi-100-de-durag"
---


**INCIBE-CERT publicó el 17 de noviembre de 2026 el aviso INCIBE-2026-901 de importancia crítica (5 sobre 5).**

## Recursos afectados

D-ESI 100 de DURAG, desde la versión 1.0.0 hasta la 01.11R0025, incluidas.

## Descripción

lcfr-hax, sagitzadik-wiz, tomash-areion y amyb-oai, en coordinación con CERT@VDE, han publicado 3 vulnerabilidades de severidad crítica en el entorno PHP integrado en D-ESI 100 de DURAG. En caso de ser explotadas podrían permitir ejecución de código remoto.

## Solución

Actualizar D-ESI 100 a 01.12R0001 o posterior.

Como medida temporal, restringir el acceso de red al equipo, en particular a los puertos TCP 55540, 56540 y 57540.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | DURAG |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | DURAG |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | DURAG |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-d-esi-100-de-durag).
