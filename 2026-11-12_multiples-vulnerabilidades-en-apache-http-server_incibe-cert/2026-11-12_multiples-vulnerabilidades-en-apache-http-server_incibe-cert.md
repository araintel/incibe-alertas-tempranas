---
titulo: "Múltiples vulnerabilidades en Apache HTTP Server"
slug: "multiples-vulnerabilidades-en-apache-http-server"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-12 00:00:00"
fecha_publicacion_iso: "2026-11-12T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-119618"]
territorio: "Internacional"
identificador: "INCIBE-2026-860"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-apache-http-server"
---


**INCIBE-CERT publicó el 12 de noviembre de 2026 el aviso INCIBE-2026-860 de importancia crítica (5 sobre 5).**

## Recursos afectados

Apache HTTP Server 2.4.55 a 2.4.70 con mod_http2. También están afectadas las versiones 2.0.8 a 2.0.42 del módulo independiente mod_h2.

Apache HTTP Server 2.4.30 a 2.4.70 con mod_md.

Apache HTTP Server 2.4.69 y 2.4.70 con mod_vhost_alias.

## Descripción

Anthropic y los investigadores Anthony Weems y Simon Scannell, de Google Cloud Vulnerability Research, han informado sobre una vulnerabilidad que podría permitir la ejecución remota de código en Apache HTTP Server. La versión 2.4.71 corrige 3 vulnerabilidades, 1 de severidad crítica, 1 alta y 1 baja.

## Solución

Actualizar Apache HTTP Server a 2.4.71 o posterior. En instalaciones que distribuyan mod_h2 por separado, aplicar una actualización del proveedor que incorpore la corrección de [CVE-2026-119618](https://www.cve.org/CVERecord?id=CVE-2026-119618). Consultar el boletín de seguridad de Apache HTTP Server.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-119618](https://www.cve.org/CVERecord?id=CVE-2026-119618) | Crítica | No | APACHE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-apache-http-server).
