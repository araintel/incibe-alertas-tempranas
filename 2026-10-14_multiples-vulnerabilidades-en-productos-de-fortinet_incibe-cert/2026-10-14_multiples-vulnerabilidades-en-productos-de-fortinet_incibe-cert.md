---
titulo: "Múltiples vulnerabilidades en productos de Fortinet"
slug: "multiples-vulnerabilidades-en-productos-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Path Traversal", "RCE", "SIEM", "Vulnerabilidad"]
cve: ["CVE-2026-106173", "CVE-2026-107656"]
territorio: "Internacional"
identificador: "INCIBE-2026-738"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-3"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-738 de importancia crítica (5 sobre 5).**

## Recursos afectados

FortiSIEM 7.5.0.

FortiSandbox, versiones comprendidas entre la 5.0.0 y la 5.0.6.

FortiSandbox, versiones comprendidas entre la 4.4.0 y la 4.4.9.

FortiSandbox PaaS, versiones comprendidas entre la 5.0.0 y la 5.0.6.

FortiSandbox PaaS 4.4, todas las versiones.

## Descripción

Gwendal Guégniaud y Adham El Karn, de Fortinet Product Security, junto con Jason McFadyen, de TrendAI Research, han informado sobre 2 vulnerabilidades de severidad crítica que, en caso de ser explotadas, podrían permitir a un atacante remoto no autenticado ejecutar código o comandos no autorizados y eludir la autenticación.

## Solución

Actualizar los productos afectados a las siguientes versiones:

FortiSIEM 7.5.1 o posterior.

FortiSandbox 5.0.7 o posterior.

FortiSandbox 4.4.10 o posterior.

FortiSandbox PaaS 5.0.7 o posterior.

FortiSandbox PaaS 4.4: migrar a una versión corregida.

Como medida temporal para FortiSIEM, Fortinet recomienda restringir el acceso al puerto TCP 27918. FortiSIEM Cloud, FortiSIEM 7.6, FortiSandbox 5.2 y FortiSandbox PaaS 5.2 no están afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-106173](https://www.cve.org/CVERecord?id=CVE-2026-106173) | Crítica | No | FORTINET |
| [CVE-2026-107656](https://www.cve.org/CVERecord?id=CVE-2026-107656) | Crítica | No | FORTINET |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-3).
