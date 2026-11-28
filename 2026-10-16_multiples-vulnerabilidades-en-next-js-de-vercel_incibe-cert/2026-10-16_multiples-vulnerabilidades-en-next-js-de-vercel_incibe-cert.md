---
titulo: "Múltiples vulnerabilidades en Next.js de Vercel"
slug: "multiples-vulnerabilidades-en-next-js-de-vercel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-16 00:00:00"
fecha_publicacion_iso: "2026-10-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "RCE", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-96889"]
territorio: "Internacional"
identificador: "INCIBE-2026-752"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-nextjs-de-vercel"
---


**INCIBE-CERT publicó el 16 de octubre de 2026 el aviso INCIBE-2026-752 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones y configuraciones de Next.js:

versiones desde la 16.0.0 hasta la 16.4.0, cuando se utiliza App Router con Cache Components y una función use cache devuelve varios vectores tipados;

versiones desde la 10.0.0 hasta la 15.5.27 y versiones posteriores a la 16.0.0 hasta la 16.4.0, cuando la API Image Optimization procesa imágenes SVG en sistemas Linux basados en glibc;

versiones desde la 13.0.0 hasta la 15.5.27 y desde la 16.0.0 hasta la 16.4.0, cuando se utiliza App Router con al menos una Server Action.

## Descripción

Vercel ha publicado 3 vulnerabilidades en Next.js: 2 de severidad crítica y una de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante remoto no autenticado ejecutar código o provocar una denegación de servicio (DoS).

## Solución

Actualizar Next.js a una de las siguientes versiones:

Next.js 15.x: versión 15.5.28;

Next.js 16.x: versión 16.4.1.

Como medida temporal para la vulnerabilidad de Image Optimization, se puede utilizar sharp 0.35.5 o posterior. La actualización de Next.js instala automáticamente una versión corregida de esta dependencia.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-96889](https://www.cve.org/CVERecord?id=CVE-2026-96889) | Crítica | No | VERCEL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-nextjs-de-vercel).
