---
titulo: "Path Traversal en FortiMail de Fortinet"
slug: "path-traversal-en-fortimail-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-02 00:00:00"
fecha_publicacion_iso: "2026-10-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Ataque", "Código arbitrario", "Explotación", "Path Traversal", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-104286"]
territorio: "Internacional"
identificador: "INCIBE-2026-692"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/path-traversal-en-fortimail-de-fortinet"
---


**INCIBE-CERT publicó el 2 de octubre de 2026 el aviso INCIBE-2026-692 de importancia crítica (5 sobre 5).**

## Recursos afectados

Gwendal Guégniaud ha informado sobre una vulnerabilidad de severidad crítica en FortiMail que, podría permitir a un atacante remoto no autenticado escribir archivos arbitrarios en el sistema afectado y ejecutar código o comandos no autorizados.

Fortinet ha confirmado que esta vulnerabilidad está siendo explotada activamente.

## Descripción

Las siguientes versiones de FortiMail:

8.0.0 hasta 8.0.1;

7.6.0 hasta 7.6.6;

7.4.0 hasta 7.4.8;

7.2.0 hasta 7.2.9.

## Solución

Las versiones corregidas indicadas por Fortinet son:

FortiMail 8.0.2 o posterior;

FortiMail 7.6.7 o posterior;

FortiMail 7.4.9 o posterior;

para la rama 7.2, migrar a una versión corregida de la rama 7.4 o posterior.

Como medida de mitigación, Fortinet recomienda deshabilitar la función Identity-Based Encryption (IBE) mediante los siguientes comandos:

config system encryption ibe

set status disable

end

Como medida alternativa, se debe impedir que la interfaz de administración de FortiMail sea accesible desde Internet y limitar su acceso exclusivamente a redes de confianza.

También se recomienda revisar los indicadores de compromiso publicados en el aviso de Fortinet para comprobar si los sistemas han sido comprometidos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-104286](https://www.cve.org/CVERecord?id=CVE-2026-104286) | Crítica | Sí | FORTINET |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/path-traversal-en-fortimail-de-fortinet).
