---
titulo: "[Actualización 04/11/2026]Múltiples vulnerabilidades en APROL de B&R"
slug: "actualizacion-04-11-2026-multiples-vulnerabilidades-en-aprol-de-b-r"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-04 00:00:00"
fecha_publicacion_iso: "2026-11-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-781"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-aprol-de-br"
---


**INCIBE-CERT publicó el 4 de noviembre de 2026 el aviso INCIBE-2026-781 de importancia crítica (5 sobre 5).**

## Recursos afectados

APROL de B&R, versiones R 4.4-65 y anteriores.

## Descripción

[AVISO PRELIMINAR] B&R ha publicado un aviso sobre dos vulnerabilidades críticas en el componente PHP de...

## Solución

B&R prevé publicar parches el 26/10/2026 para R 4.4-65 y el 29/10/2026 para R 4.4-01. El boletín no confirma todavía su disponibilidad ni identifica las versiones corregidas.

Hasta disponer de los parches e instalarlos:

Restringir el tráfico HTTP(S) dirigido a APROL, especialmente desde redes no confiables.

Limitar el acceso físico y lógico a personal de confianza.

Mantener los sistemas de control separados de otras redes y sin conexión directa a Internet.

Consultar el boletín del fabricante e instalar los parches cuando estén disponibles.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | B&R |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | B&R |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-aprol-de-br).
