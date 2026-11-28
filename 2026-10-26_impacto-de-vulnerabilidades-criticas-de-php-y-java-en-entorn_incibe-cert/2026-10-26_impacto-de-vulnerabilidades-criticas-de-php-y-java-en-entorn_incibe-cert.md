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

[Actualización 13/11/2026]

Instalaciones de Sage CRM cuyo servicio Apache Tomcat utiliza una versión vulnerable de Eclipse Temurin OpenJRE 8. Sage distribuye este entorno Java desde Sage CRM 2023 R2. La exposición depende de los certificados presentes en el almacén de confianza que utiliza el servicio.

## Descripción

Sage ha publicado tres comunicaciones sobre vulnerabilidades críticas de PHP y Java relacionadas con entornos de Sage CRM.

El compromiso de una integración PHP vulnerable podría exponer credenciales y permitir acceder a datos del CRM según los permisos concedidos. La vulnerabilidad de Java podría permitir suplantar servicios y comprometer comunicaciones.

Sage ha aplazado el lanzamiento de Sage CRM 2026 R2 mientras investiga el impacto en Eclipse Temurin y valida una solución.

## Solución

Identificar las integraciones PHP, actualizar su entorno a una versión corregida compatible y confirmar con su proveedor la aplicación de los parches. Revisar permisos, credenciales y registros. No se requiere un parche de Sage CRM para corregir PHP.

Respaldar la configuración y comprobar Tomcat y las integraciones después de los cambios. Actualizar Java en el servidor no garantiza que Tomcat utilice ese entorno.

Sage no ha confirmado una nueva fecha para Sage CRM 2026 R2.

[Actualización 13/11/2026]

Identificar la instalación de Java y el almacén de confianza que utiliza el servicio Apache Tomcat de Sage CRM. Para Temurin 8 en Windows x64, actualizar a 8u512-b09 o a una versión corregida compatible posterior. Eclipse Adoptium también publicó Temurin 11.0.33+10 para los entornos compatibles con Java 11.

En instalaciones que utilicen Oracle JRE 8, aplicar Oracle Java 8u511 b33 o una versión corregida posterior. Si se aplaza la actualización, aplicar las mitigaciones de la alerta de Oracle.

Si se aplaza la actualización de Temurin, detener Tomcat, hacer una copia de seguridad de cacerts o del almacén personalizado que utilice el servicio y comprobar qué certificados contiene. Retirar las CA raíz afectadas según la guía de Sage y las indicaciones de Eclipse Adoptium. Adoptium retiró emSign ECC Root CA - G3 y AAA Certificate Services del almacén de Temurin y mantiene la confianza en emSign Root CA - G1.

Tras los cambios, reiniciar Tomcat y comprobar que rechaza las cadenas de certificados afectadas y que funcionan las prestaciones del CRM que dependen de Java y sus integraciones. Si se habilita la comprobación de revocación como medida temporal, aplicar al entorno de Tomcat las propiedades -Dcom.sun.net.ssl.checkRevocation=true y -Dcom.sun.security.enableCRLDP=true y verificar el acceso a los servicios de revocación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | SAGE |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | SAGE |
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | SAGE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-y-java-en-entornos-de-sage-crm).
