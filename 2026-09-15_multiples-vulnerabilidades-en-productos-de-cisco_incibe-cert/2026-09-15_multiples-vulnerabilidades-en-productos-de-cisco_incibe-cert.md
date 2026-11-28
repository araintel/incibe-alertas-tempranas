---
titulo: "Múltiples vulnerabilidades en productos de Cisco"
slug: "multiples-vulnerabilidades-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-15 00:00:00"
fecha_publicacion_iso: "2026-09-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Cisco", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Inyección", "Path Traversal", "RCE", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-20353", "CVE-2026-76440", "CVE-2026-76441", "CVE-2026-76442", "CVE-2026-76443", "CVE-2026-76461"]
territorio: "Internacional"
identificador: "INCIBE-2026-630"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-14"
---


**INCIBE-CERT publicó el 15 de septiembre de 2026 el aviso INCIBE-2026-630 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones: 15.5 y anteriores, 16.0 y 16.5 de:

Cisco Secure Email Gateway, tanto en dispositivos físicos como virtuales;

Cisco Secure Email y Web Manager;

Cisco AsyncOS para Cisco Secure Email Gateway.

## Descripción

Cisco ha publicado 6 vulnerabilidades: 5 de severidad crítica y una de severidad alta que, en caso de ser explotadas, podrían permitir la ejecución remota de código con privilegios de administrador, el acceso no autorizado a recursos, path traversal, inyecciones de código, comandos o SQL, Cross-Site Scripting (XSS) y denegación de servicio (DoS).

Cisco ha confirmado la explotación activa de [CVE-2026-76461](https://www.cve.org/CVERecord?id=CVE-2026-76461).

## Solución

Actualizar los productos afectados a las siguientes versiones:

Cisco Secure Email Gateway 15.5 y anteriores: 15.5.5-014;

Cisco Secure Email Gateway 16.0: migrar a una versión corregida;

Cisco Secure Email Gateway 16.5: 16.5.0-780;

Cisco Secure Email and Web Manager 15.5 y anteriores: 15.5.5-006;

Cisco Secure Email and Web Manager 16.0: migrar a una versión corregida;

Cisco Secure Email and Web Manager 16.5: 16.5.0-429;

Cisco AsyncOS para Cisco Secure Email Gateway 15.5: 15.5.5-014;

Cisco AsyncOS para Cisco Secure Email Gateway 16.0: 16.0.4-302;

Cisco AsyncOS para Cisco Secure Email Gateway 16.5: 16.5.0-780.

Cisco recomienda migrar Secure Email Gateway a la versión 16.5.0-780. No existen soluciones alternativas que corrijan estas vulnerabilidades.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76461](https://www.cve.org/CVERecord?id=CVE-2026-76461) | Crítica | Sí | CISCO |
| [CVE-2026-76440](https://www.cve.org/CVERecord?id=CVE-2026-76440) | Crítica | No | CISCO |
| [CVE-2026-76441](https://www.cve.org/CVERecord?id=CVE-2026-76441) | Crítica | No | CISCO |
| [CVE-2026-20353](https://www.cve.org/CVERecord?id=CVE-2026-20353) | Crítica | No | CISCO |
| [CVE-2026-76443](https://www.cve.org/CVERecord?id=CVE-2026-76443) | Crítica | No | CISCO |
| [CVE-2026-76442](https://www.cve.org/CVERecord?id=CVE-2026-76442) | Alta | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-14).
