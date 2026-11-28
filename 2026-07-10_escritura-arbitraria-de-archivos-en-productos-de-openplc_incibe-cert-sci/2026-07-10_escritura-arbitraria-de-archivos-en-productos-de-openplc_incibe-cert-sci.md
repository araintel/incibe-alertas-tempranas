---
titulo: "Escritura arbitraria de archivos en productos de OpenPLC"
slug: "escritura-arbitraria-de-archivos-en-productos-de-openplc"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-10 00:00:00"
fecha_publicacion_iso: "2026-07-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Infraestructura crítica", "RCE", "Sector aguas", "Sector energía", "Sector transporte", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-14480"]
territorio: "Internacional"
identificador: "INCIBE-2026-477"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-arbitraria-de-archivos-en-productos-de-openplc"
---


**INCIBE-CERT publicó el 10 de julio de 2026 el aviso INCIBE-2026-477 de importancia crítica (5 sobre 5).**

## Recursos afectados

OpenPLC v3.

## Descripción

Grady DeRosa ha informado sobre una vulnerabilidad de severidad critica que, en caso de ser explotada, podría permitir a un atacante autenticado escribir archivos arbitrarios en el sistema de archivos y escalar esto a la ejecución de código nativo arbitrario a través del proceso normal de compilación de programas de OpenPLC, lo que potencialmente resultaría en la ejecución de código como el usuario de tiempo de ejecución de OpenPLC.

## Solución

OpenPLC recomienda a los usuarios actualizar a OpenPLC v4, ya que OpenPLC v3 ha llegado al final de su ciclo de vida y ya no recibe parches, correcciones de errores ni actualizaciones de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-14480](https://www.cve.org/CVERecord?id=CVE-2026-14480) | Crítica | No | OpenPLC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-arbitraria-de-archivos-en-productos-de-openplc).
