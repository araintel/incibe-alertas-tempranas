---
titulo: "Desbordamiento de búfer en GitLab"
slug: "desbordamiento-de-bufer-en-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-23 00:00:00"
fecha_publicacion_iso: "2026-11-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "RCE", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-132825"]
territorio: "Internacional"
identificador: "INCIBE-2026-933"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-gitlab"
---


**INCIBE-CERT publicó el 23 de noviembre de 2026 el aviso INCIBE-2026-933 de importancia crítica (5 sobre 5).**

## Recursos afectados

Instalaciones autogestionadas de GitLab Community Edition (CE) y Enterprise Edition (EE) en las siguientes versiones:

Todas las versiones anteriores a 19.4.10.

Rama 19.5, desde 19.5.0 hasta 19.5.7.

Rama 19.6, versión 19.6.0.

## Descripción

Stephan Lipp, de Ada Logics, y Anthropic han informado sobre 1 vulnerabilidad en Ruby que GitLab clasifica de severidad crítica. Al procesar determinadas cadenas de texto, una instancia vulnerable podría sufrir la caída del proceso de la aplicación o, en determinadas condiciones, permitir la ejecución remota de código con sus permisos.

## Solución

Actualizar GitLab CE o EE a 19.4.10, 19.5.8 o 19.6.1, según la rama instalada, o a una versión posterior corregida. Los paquetes oficiales de Linux y las imágenes de contenedor incorporan la corrección de Ruby.

En instalaciones compiladas desde el código fuente, recompilar también el intérprete de Ruby que ejecuta GitLab. Utilizar Ruby 3.3.14 o 3.4.13, o una versión posterior de la misma serie. Actualizar únicamente el código de GitLab dejaría en uso el intérprete vulnerable.

GitLab ya ha aplicado la corrección en GitLab.com y GitLab Dedicated. Sus clientes no necesitan intervenir.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-132825](https://www.cve.org/CVERecord?id=CVE-2026-132825) | Crítica | No | GITLAB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-gitlab).
