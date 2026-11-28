---
titulo: "Ejecución remota de código en Confluence Data Center de Atlassian"
slug: "ejecucion-remota-de-codigo-en-confluence-data-center-de-atlassian"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-90436"]
territorio: "Internacional"
identificador: "INCIBE-2026-848"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-confluence-data-center-de-atlassian"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-848 de importancia crítica (5 sobre 5).**

## Recursos afectados

Confluence Data Center, ramas 1.x a 9.x, cuando esté habilitada la función Remote API (XML-RPC & SOAP). Atlassian identifica 9.2.28 como versión corregida de la rama 9.2 LTS. La función se retiró en Confluence Data Center 10.0.

## Descripción

Atlassian ha publicado un aviso sobre una vulnerabilidad crítica en la biblioteca Apache Axis que utiliza Confluence Data Center. Un atacante remoto sin autenticar podría ejecutar código en el servidor si la API remota está habilitada.

## Solución

Actualizar cuanto antes a Confluence Data Center 9.2.28 de la rama LTS o a una versión soportada de la rama 10.x o posterior.

Si se aplaza la actualización, deshabilitar Remote API (XML-RPC & SOAP) desde la configuración general y guardar el cambio. Comprobar antes si hay scripts, automatizaciones o complementos que dependan de esa función. Consultar las instrucciones de Atlassian.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-90436](https://www.cve.org/CVERecord?id=CVE-2026-90436) | Crítica | No | ATLASSIAN |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-confluence-data-center-de-atlassian).
