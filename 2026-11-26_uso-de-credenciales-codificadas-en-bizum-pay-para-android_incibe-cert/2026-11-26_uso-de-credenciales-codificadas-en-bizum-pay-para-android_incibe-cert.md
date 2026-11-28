---
titulo: "Uso de credenciales codificadas en Bizum Pay para Android"
slug: "uso-de-credenciales-codificadas-en-bizum-pay-para-android"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Vulnerabilidad"]
cve: ["CVE-2026-127041"]
territorio: "Internacional"
identificador: "INCIBE-2026-956"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-credenciales-codificadas-en-bizum-pay-para-android"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-956 de importancia alta (4 sobre 5).**

## Recursos afectados

Bizum Pay para Android: versiones anteriores a la actualización del 9 de septiembre de 2026. Sin posibilidad actual de uso de versiones afectadas.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad en Bizum Pay de Bizum, una aplicación de pago móvil. Con alcance limitado a comunicaciones auxiliares con el backend, sin afectar a comunicaciones críticas ni a las vinculadas a la operativa de negocio. La vulnerabilidad ha sido descubierta por Sergio Martin de la Fuente.

El identificador, la puntuación base CVSS v4.0, el vector y el tipo de vulnerabilidad CWE son los siguientes:

[CVE-2026-127041](https://www.cve.org/CVERecord?id=CVE-2026-127041): CVSS v4.0: 8.8 | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N | CWE-798

## Solución

Actualizar Bizum Pay para Android a la última versión disponible en Google Play. Bizum publicó el 9 de septiembre de 2026 una actualización (versión 2.3.0) que incorpora un mecanismo de autenticación dinámico y específico para cada instalación. Además, el 28 de septiembre, tras actualización de los usuarios a la nueva versión, las versiones anteriores dejaron de ser operativas al deshabilitarse los accesos necesarios para su funcionamiento. En ningún caso se han observado accesos ilegítimos previos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127041](https://www.cve.org/CVERecord?id=CVE-2026-127041) | Alta | No | Bizum |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-credenciales-codificadas-en-bizum-pay-para-android).
