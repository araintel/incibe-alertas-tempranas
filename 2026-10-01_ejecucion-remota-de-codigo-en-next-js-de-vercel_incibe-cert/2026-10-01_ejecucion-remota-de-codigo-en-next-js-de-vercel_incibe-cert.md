---
titulo: "Ejecución remota de código en Next.js de Vercel"
slug: "ejecucion-remota-de-codigo-en-next-js-de-vercel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-01 00:00:00"
fecha_publicacion_iso: "2026-10-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "RCE", "Software", "Vulnerabilidad", "Web"]
cve: []
territorio: "Internacional"
identificador: "INCIBE-2026-686"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-nextjs-de-vercel"
---


**INCIBE-CERT publicó el 1 de octubre de 2026 el aviso INCIBE-2026-686 de importancia crítica (5 sobre 5).**

## Recursos afectados

Next.js, versiones desde la 16.2.0 y anteriores a la 16.3.6, cuando se utiliza la implementación de ImageResponse para Node.js y se incorporan valores controlados por un atacante en el contenido, los atributos o los estilos SVG.

Las aplicaciones que utilizan la implementación de ImageResponse para Edge o que no procesan valores controlados por un atacante en el contenido SVG no están afectadas.

## Descripción

Los investigadores RaghavMaheshwari124 y rafabd1 han informado sobre una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto ejecutar código en el servidor mediante contenido especialmente manipulado procesado por la función ImageResponse de Next.js.

## Solución

Actualizar Next.js a la versión 16.3.6 o posterior.

Si la actualización no puede aplicarse inmediatamente, se recomienda no incluir valores controlados por usuarios o atacantes en el contenido, los atributos o los estilos SVG procesados por la implementación de ImageResponse para Node.js.

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-nextjs-de-vercel).
