---
titulo: "Múltiples vulnerabilidades en Sage CRM"
slug: "multiples-vulnerabilidades-en-sage-crm"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-14 00:00:00"
fecha_publicacion_iso: "2026-12-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Apache", "Autenticación", "Cifrado", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Java", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-116561", "CVE-2026-118028", "CVE-2026-133325", "CVE-2026-95517"]
territorio: "Internacional"
identificador: "INCIBE-2026-1017"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sage-crm"
---


**INCIBE-CERT publicó el 14 de diciembre de 2026 el aviso INCIBE-2026-1017 de importancia crítica (5 sobre 5).**

## Recursos afectados

Instalaciones de Sage CRM con Apache Tomcat 9.0.x o 10.1.x que no incorporen las actualizaciones y los cambios de configuración recomendados. Sage indica que el aviso se aplica a todas las versiones, incluida Sage CRM 2026 R2, y enumera estas versiones con soporte:

Sage CRM 2023 R1, 2023 R2, 2024 R1, 2024 R2, 2025 R1 y 2026 R1: Apache Tomcat 9.0.x.

Sage CRM 2026 R2: Apache Tomcat 10.1.x.

La exposición concreta depende de la versión de Tomcat y del uso de clústeres, reglas de reescritura y Jakarta Authentication.

## Descripción

Sage ha publicado un aviso sobre 13 vulnerabilidades en Apache Tomcat, integrado en Sage CRM: 4 de severidad crítica, 8 altas y 1 media, según las puntuaciones CVSS recogidas en NVD. Su explotación podría permitir el acceso no autorizado a comunicaciones del clúster, la exposición o modificación de datos y la denegación de servicio, dependiendo de las funcionalidades y la configuración utilizadas.

## Solución

Sage recomienda actualizar manualmente Apache Tomcat dentro de la rama correspondiente:

Sage CRM 2026 R1 y versiones anteriores con Tomcat 9.0.x: actualizar a Tomcat 9.0.125.

Sage CRM 2026 R2 con Tomcat 10.1.x: actualizar a Tomcat 10.1.63.

La guía manual de Sage se aplica hasta Sage CRM 2026 R1 y a Tomcat 9.0.x. Debe probarse previamente en un entorno de pruebas, conservar una copia de la instalación y su configuración, detener IIS y el servicio Tomcat durante la sustitución y comprobar los registros y las funciones de Sage CRM al reiniciarlos. Este procedimiento no debe utilizarse para migrar a Tomcat 10 ni aplicarse directamente a Sage CRM 2026 R2.

Si se utiliza EncryptInterceptor, la actualización por sí sola no elimina sus problemas: Apache ha desaconsejado ese mecanismo y recomienda sustituirlo por cifrado TLS con claves precompartidas para las comunicaciones del clúster. Hasta completar la corrección de [CVE-2026-133325](https://www.cve.org/CVERecord?id=CVE-2026-133325), usar TLS 1.2 en lugar de TLS 1.3 para ese transporte.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-133325](https://www.cve.org/CVERecord?id=CVE-2026-133325) | Crítica | No | SAGE |
| [CVE-2026-118028](https://www.cve.org/CVERecord?id=CVE-2026-118028) | Crítica | No | SAGE |
| [CVE-2026-95517](https://www.cve.org/CVERecord?id=CVE-2026-95517) | Crítica | No | SAGE |
| [CVE-2026-116561](https://www.cve.org/CVERecord?id=CVE-2026-116561) | Crítica | No | SAGE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sage-crm).
