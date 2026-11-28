---
titulo: "Path Traversal en FortiMail de Fortinet"
slug: "path-traversal-en-fortimail-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-08 00:00:00"
fecha_publicacion_iso: "2026-10-08T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Explotación", "Path Traversal", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-104286"]
territorio: "Internacional"
identificador: "INCIBE-2026-717"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/path-traversal-en-fortimail-de-fortinet-0"
---


**INCIBE-CERT publicó el 8 de octubre de 2026 el aviso INCIBE-2026-717 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones de FortiMail:

8.0.0 a 8.0.1;

7.6.0 a 7.6.6;

7.4.0 a 7.4.8;

7.2.0 a 7.2.9.

## Descripción

Fortinet ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto no autenticado escribir archivos arbitrarios en el sistema y ejecutar código o comandos no autorizados.

Fortinet y CISA han confirmado la explotación activa de [CVE-2026-104286](https://www.cve.org/CVERecord?id=CVE-2026-104286).

## Solución

Actualizar FortiMail a una de las siguientes versiones:

8.0.2 o posterior;

7.6.7 o posterior;

7.4.9 o posterior.

Los sistemas de la rama 7.2 deben migrarse a FortiMail 7.4.9 o posterior.

Cuando no sea posible actualizar inmediatamente, Fortinet recomienda deshabilitar la función Identity-Based Encryption (IBE) o restringir el acceso a las interfaces de administración y webmail desde redes de confianza.

FortiMail Cloud fue corregido por el fabricante el 5 de octubre de 2026 y no requiere ninguna actuación por parte de los clientes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-104286](https://www.cve.org/CVERecord?id=CVE-2026-104286) | Crítica | Sí | FORTINET |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/path-traversal-en-fortimail-de-fortinet-0).
