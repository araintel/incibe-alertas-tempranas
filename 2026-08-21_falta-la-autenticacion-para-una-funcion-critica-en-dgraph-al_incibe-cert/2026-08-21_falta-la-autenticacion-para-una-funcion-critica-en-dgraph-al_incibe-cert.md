---
titulo: "Falta la autenticación para una función crítica en Dgraph Alpha"
slug: "falta-la-autenticacion-para-una-funcion-critica-en-dgraph-alpha"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-21 00:00:00"
fecha_publicacion_iso: "2026-08-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Escalada de privilegios", "Vulnerabilidad"]
cve: ["CVE-2026-54061"]
territorio: "Internacional"
identificador: "INCIBE-2026-573"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/falta-la-autenticacion-para-una-funcion-critica-en-dgraph-alpha"
---


**INCIBE-CERT publicó el 21 de agosto de 2026 el aviso INCIBE-2026-573 de importancia crítica (5 sobre 5).**

## Recursos afectados

Dgraph versiones anteriores a la 25.3.5.

## Descripción

U-ktdi ha reportado una vulnerabilidad crítica en Dgraph Alpha que podría permitir a un atacante no autenticado, que pueda acceder al puerto gRPC público, borrar el almacenamiento de un grupo Dgraph seleccionado, o reemplazarlo con datos de flujo Badger proporcionados por el atacante. En implementaciones con ACL habilitadas, el grupo 1 almacena los predicados internos/ACL, por lo que reemplazar el grupo 1 también puede provocar una escalada de privilegios.

## Solución

Actualizar a la versión 25.3.5 o posteriores.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-54061](https://www.cve.org/CVERecord?id=CVE-2026-54061) | Crítica | No | DGRAPH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/falta-la-autenticacion-para-una-funcion-critica-en-dgraph-alpha).
