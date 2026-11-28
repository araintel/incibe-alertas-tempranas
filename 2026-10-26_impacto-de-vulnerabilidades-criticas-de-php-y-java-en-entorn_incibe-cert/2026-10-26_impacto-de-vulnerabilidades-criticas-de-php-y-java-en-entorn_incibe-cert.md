---
titulo: "Impacto de vulnerabilidades críticas de PHP y Java en entornos de Sage CRM"
slug: "impacto-de-vulnerabilidades-criticas-de-php-y-java-en-entornos-de-sage-crm"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-91403"]
territorio: "Internacional"
identificador: "INCIBE-2026-788"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-y-java-en-entornos-de-sage-crm"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-788 de importancia crítica (5 sobre 5).**

## Recursos afectados

Aplicaciones e integraciones de terceros conectadas a Sage CRM que utilicen PHP vulnerable. La arquitectura estándar de Sage CRM no utiliza PHP y no está directamente afectada.

Instalaciones de Sage CRM que utilicen una versión afectada de Oracle JRE 8. Debe comprobarse el entorno Java utilizado por Apache Tomcat.

Sage continúa investigando el posible impacto en Eclipse Temurin OpenJRE 8 y 11. No ha confirmado una vía de explotación directa mediante las funciones estándar del CRM.

## Descripción

[AVISO PRELIMINAR] Sage ha publicado tres comunicaciones sobre vulnerabilidades críticas de PHP y Java...

## Solución

Identificar las integraciones PHP, actualizar su entorno a una versión corregida compatible y confirmar con su proveedor la aplicación de los parches. Revisar permisos, credenciales y registros. No se requiere un parche de Sage CRM para corregir PHP.

Identificar el entorno Java utilizado realmente por Tomcat y aplicar la actualización correspondiente. Si no puede actualizarse, seguir las mitigaciones de Oracle sobre confianza y revocación de certificados.

Respaldar la configuración y comprobar Tomcat y las integraciones después de los cambios. Actualizar Java en el servidor no garantiza que Tomcat utilice ese entorno.

Sage no ha confirmado una nueva fecha para Sage CRM 2026 R2.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | SAGE |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | SAGE |
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | SAGE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-y-java-en-entornos-de-sage-crm).
