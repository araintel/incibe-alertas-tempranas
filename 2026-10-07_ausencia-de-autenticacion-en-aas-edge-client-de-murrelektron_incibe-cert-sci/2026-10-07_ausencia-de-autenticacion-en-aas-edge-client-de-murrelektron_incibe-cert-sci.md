---
titulo: "Ausencia de autenticación en AAS Edge Client de Murrelektronik"
slug: "ausencia-de-autenticacion-en-aas-edge-client-de-murrelektronik"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Autenticación", "Divulgación de información", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-94293"]
territorio: "Internacional"
identificador: "INCIBE-2026-707"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ausencia-de-autenticacion-en-aas-edge-client-de-murrelektronik"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-707 de importancia crítica (5 sobre 5).**

## Recursos afectados

Todas las versiones de Murrelektronik Software AAS Edge Client.

## Descripción

kta1kri ha informado sobre una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto no autenticado leer o modificar los datos de los submodelos Asset Administration Shell (AAS). La información manipulada se almacenaría localmente y se enviaría al servidor AAS central configurado.

## Solución

Murrelektronik no publicará una actualización, ya que AAS Edge Client es una implementación de referencia que no estaba destinada a entornos de producción y ha dejado de mantenerse.

Se recomienda interrumpir su uso y eliminar las implementaciones existentes, así como cualquier copia del código fuente y de la imagen del contenedor.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-94293](https://www.cve.org/CVERecord?id=CVE-2026-94293) | Crítica | No | MURRELEKTRONIK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ausencia-de-autenticacion-en-aas-edge-client-de-murrelektronik).
