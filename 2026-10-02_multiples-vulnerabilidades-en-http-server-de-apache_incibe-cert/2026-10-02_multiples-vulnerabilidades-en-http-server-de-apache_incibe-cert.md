---
titulo: "Múltiples vulnerabilidades en HTTP Server de Apache"
slug: "multiples-vulnerabilidades-en-http-server-de-apache"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-02 00:00:00"
fecha_publicacion_iso: "2026-10-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Apache", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Vulnerabilidad"]
cve: ["CVE-2026-56154", "CVE-2026-57941", "CVE-2026-59797"]
territorio: "Internacional"
identificador: "INCIBE-2026-696"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-http-server-de-apache"
---


**INCIBE-CERT publicó el 2 de octubre de 2026 el aviso INCIBE-2026-696 de importancia crítica (5 sobre 5).**

## Recursos afectados

Apache HTTP Server, versiones 2.4.0 hasta 2.4.68.

Algunas vulnerabilidades afectan únicamente a determinados módulos, configuraciones o rangos de versiones incluidos dentro de este intervalo.

## Descripción

Apache Software Foundation ha publicado 20 vulnerabilidades: 3 de ellas de severidad círtica que, en caso de ser explotadas, podrían permitir ejecutar código arbitrario, provocar una denegación de servicio (DoS), divulgar información, eludir controles de autenticación, manipular peticiones o respuestas HTTP y establecer conexiones con sistemas no autorizados.

## Solución

Actualizar Apache HTTP Server a la versión 2.4.69.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-57941](https://www.cve.org/CVERecord?id=CVE-2026-57941) | Crítica | No | APACHE |
| [CVE-2026-56154](https://www.cve.org/CVERecord?id=CVE-2026-56154) | Crítica | No | APACHE |
| [CVE-2026-59797](https://www.cve.org/CVERecord?id=CVE-2026-59797) | Crítica | No | APACHE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-http-server-de-apache).
