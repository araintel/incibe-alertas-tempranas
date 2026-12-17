---
titulo: "Divulgación de información en el módulo JSON:API del núcleo de Drupal"
slug: "divulgacion-de-informacion-en-el-modulo-json-api-del-nucleo-de-drupal"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "CMS", "Confidencialidad", "Control de acceso", "Datos", "Divulgación de información", "Explotación", "Permisos", "Vulnerabilidad"]
cve: ["CVE-2026-154269"]
territorio: "Internacional"
identificador: "INCIBE-2026-1039"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/divulgacion-de-informacion-en-el-modulo-jsonapi-del-nucleo-de-drupal"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1039 de importancia crítica (5 sobre 5).**

## Recursos afectados

Están afectados los sitios que tienen instalado el módulo JSON:API del núcleo de Drupal y utilizan alguna de las siguientes versiones.

Versiones anteriores a 10.6.24.

Drupal 11 desde 11.0.0 hasta 11.4.14, ambas incluidas.

Drupal 11.5.0.

Drupal 12.0.0.

## Descripción

Alejandro Pacheco, Amandeep Singh, Kris Olafson, Lee Rowlands, Drew Webber, David Sarkisyan, Whippet (VenusTech ADLab) y Dickson Wu han informado sobre 1 vulnerabilidad de severidad crítica en el módulo JSON:API del núcleo de Drupal. Su explotación permite a un atacante sin autenticar consultar datos restringidos del sitio web.

El equipo de seguridad de Drupal ha confirmado la explotación activa de [CVE-2026-154269](https://www.cve.org/CVERecord?id=CVE-2026-154269).

## Solución

Actualizar de inmediato el núcleo de Drupal según la rama instalada.

Drupal 12.0.x. Instalar la versión 12.0.1.

Drupal 11.5.x. Instalar la versión 11.5.1.

Drupal 11.4.x. Instalar la versión 11.4.15.

Drupal 11.3.x y ramas anteriores de Drupal 11. Migrar a una rama con soporte que incluya la corrección.

Drupal 10. Instalar la actualización excepcional 10.6.24 y migrar cuanto antes a una versión corregida de Drupal 11.4 o posterior. Drupal 8, 9 y 10 han finalizado su periodo de soporte.

Si no es posible actualizar de inmediato, desinstalar temporalmente JSON:API. Drupal Steward solo bloquea algunos de los ataques conocidos. Los sitios que utilicen otros módulos de servicios web, como GraphQL, también deben aplicar sus últimas actualizaciones de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-154269](https://www.cve.org/CVERecord?id=CVE-2026-154269) | Crítica | Sí | Drupal |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/divulgacion-de-informacion-en-el-modulo-jsonapi-del-nucleo-de-drupal).
