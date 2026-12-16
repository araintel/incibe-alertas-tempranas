---
titulo: "Inyección de código en GitLab"
slug: "inyeccion-de-codigo-en-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Desarrollo SW", "DevOps - DevSecOps", "Imágenes", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2026-151084"]
territorio: "Internacional"
identificador: "INCIBE-2026-1029"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-gitlab"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1029 de importancia crítica (5 sobre 5).**

## Recursos afectados

Instalaciones autogestionadas de GitLab CE y EE en los siguientes intervalos, ambos extremos incluidos.

Desde la versión 18.7.0 hasta la 19.4.12.

Desde la versión 19.5.0 hasta la 19.5.10.

Desde la versión 19.6.0 hasta la 19.6.3.

## Descripción

GitLab ha publicado 1 vulnerabilidad de severidad crítica en las ediciones Community Edition (CE) y Enterprise Edition (EE). En determinadas condiciones, el procesamiento de los metadatos de una imagen manipulada podría permitir a un atacante ejecutar código en el servidor.

## Solución

Actualizar cuanto antes las instalaciones autogestionadas siguiendo la guía de actualización de GitLab.

En las ramas 19.4, 19.5 y 19.6, instalar las versiones 19.4.13, 19.5.11 y 19.6.4, respectivamente, o una posterior compatible. Desde una rama anterior, seguir la ruta de actualización hasta una versión corregida.

En instalaciones compiladas a partir del código fuente, actualizar también ExifTool a la versión 13.68 o posterior y comprobar que el sistema utiliza esa versión. Los paquetes oficiales de Linux y las imágenes de contenedor corregidas ya la incluyen.

Revisar los registros de GitLab Workhorse con la regla de detección publicada por GitLab para identificar posibles intentos de explotación.

GitLab ya incorpora la corrección. Los clientes de GitLab Dedicated no tienen que realizar ninguna acción.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-151084](https://www.cve.org/CVERecord?id=CVE-2026-151084) | Crítica | No | GITLAB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-gitlab).
