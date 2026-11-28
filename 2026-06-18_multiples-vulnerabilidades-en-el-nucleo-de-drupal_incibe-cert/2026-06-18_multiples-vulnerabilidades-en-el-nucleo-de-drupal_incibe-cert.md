---
titulo: "Múltiples vulnerabilidades en el núcleo de Drupal"
slug: "multiples-vulnerabilidades-en-el-nucleo-de-drupal"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-18 00:00:00"
fecha_publicacion_iso: "2026-06-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "CMS", "Inyección", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-55803", "CVE-2026-55804", "CVE-2026-55806", "CVE-2026-55807", "CVE-2026-55808"]
territorio: "Internacional"
identificador: "INCIBE-2026-439"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-nucleo-de-drupal"
---


**INCIBE-CERT publicó el 18 de junio de 2026 el aviso INCIBE-2026-439 de importancia crítica (5 sobre 5).**

## Recursos afectados

Drupal core:

Todas las versiones anteriores a 10.5.12;

Desde 10.6.0 hasta 10.6.10 (incluidas);

Todas las versiones 11.0.x;

Todas las versiones 11.1.x;

Desde 11.2.0 hasta 11.2.13 (incluidas);

Desde 11.3.0 hasta 11.3.11 (incluidas).

## Descripción

Drupal ha publicado 5 vulnerabilidades: 1 de severidad crítica, 3 de severidad alta y 1 de severidad media que, en caso de ser explotadas, podría permitir a un atacante inyectar objetos PHP, subir cualquier tipo de archivo o realizar solicitudes del lado del servidor.

## Solución

Según la versión del producto de la que se disponga, actualizar a alguna de las siguientes versiones:

Drupal 11.3.x: 11.3.12.

Drupal 11.2.x: 11.2.14.

Drupal 10.6.x: 10.6.11.

Drupal 10.5.x: 10.5.12.

Las versiones Drupal 11.1.x, Drupal 11.0.x, Drupal 10.4.x y anteriores han llegado al final de su ciclo de vida y no reciben soporte de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-55803](https://www.cve.org/CVERecord?id=CVE-2026-55803) | Crítica | No | Drupal |
| [CVE-2026-55804](https://www.cve.org/CVERecord?id=CVE-2026-55804) | Alta | No | Drupal |
| [CVE-2026-55807](https://www.cve.org/CVERecord?id=CVE-2026-55807) | Alta | No | Drupal |
| [CVE-2026-55808](https://www.cve.org/CVERecord?id=CVE-2026-55808) | Alta | No | Drupal |
| [CVE-2026-55806](https://www.cve.org/CVERecord?id=CVE-2026-55806) | Media | No | Drupal |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-nucleo-de-drupal).
