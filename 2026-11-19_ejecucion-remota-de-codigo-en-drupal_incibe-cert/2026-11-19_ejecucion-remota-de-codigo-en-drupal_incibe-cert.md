---
titulo: "Ejecución remota de código en Drupal"
slug: "ejecucion-remota-de-codigo-en-drupal"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "CMS", "Código arbitrario", "Control de acceso", "PHP", "RCE", "Web"]
cve: ["CVE-2026-132165"]
territorio: "Internacional"
identificador: "INCIBE-2026-916"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-drupal"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-916 de importancia crítica (5 sobre 5).**

## Recursos afectados

Drupal anterior a 10.6.22.

Drupal desde 11.0.0 hasta antes de 11.3.22.

Drupal desde 11.4.0 hasta antes de 11.4.13.

## Descripción

Anthropic ha identificado mediante OSS Scanner 1 vulnerabilidad de severidad crítica según la escala de Drupal. En determinadas condiciones, un atacante sin autenticar podría utilizar el instalador para iniciar una reinstalación, tomar el control de un sitio existente o ejecutar código en el servidor.

## Solución

Actualizar a Drupal 10.6.22, 11.3.22 o 11.4.13, según la rama. Los sitios que utilicen Drupal 8, Drupal 9 o una rama sin soporte de Drupal 10 u 11 deben migrar a una versión con cobertura de seguridad.

Proteger el instalador de los sitios ya desplegados siguiendo la guía de Drupal para proteger el instalador. Esta medida también se puede aplicar si la actualización debe esperar. Drupal Steward cubre las vías de ataque conocidas y el proyecto recomienda actualizar igualmente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-132165](https://www.cve.org/CVERecord?id=CVE-2026-132165) | Crítica | Sí | Drupal |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-drupal).
