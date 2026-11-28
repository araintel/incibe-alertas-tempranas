---
titulo: "Vulnerabilidad de ejecución de comandos en Nuxt DevTools"
slug: "vulnerabilidad-de-ejecucion-de-comandos-en-nuxt-devtools"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-06 00:00:00"
fecha_publicacion_iso: "2026-08-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Control de acceso", "Desarrollo SW", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-71319"]
territorio: "Internacional"
identificador: "INCIBE-2026-535"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-de-ejecucion-de-comandos-en-nuxt-devtools"
---


**INCIBE-CERT publicó el 6 de agosto de 2026 el aviso INCIBE-2026-535 de importancia crítica (5 sobre 5).**

## Recursos afectados

nuxt/devtools en versiones anteriores a 3.3.1.

## Descripción

TazmiDev y anzuukino han publicado una vulnerabilidad en Nuxt DevTools, (solo en modo de desarrollo), expone un canal RPC bidireccional sobre el WebSocket de Vite HMR sin autenticación, lo que permitiría a un atacante la ejecución de comandos arbitrarios en el servidor del desarrollador.

## Solución

Se recomienda actualizar a la versión 3.3.1.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-71319](https://www.cve.org/CVERecord?id=CVE-2026-71319) | Crítica | No | NUXT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-de-ejecucion-de-comandos-en-nuxt-devtools).
