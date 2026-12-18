---
titulo: "Omisión de autenticación en Keycloak y Red Hat Single Sign-On"
slug: "omision-de-autenticacion-en-keycloak-y-red-hat-single-sign-on"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Gestión de identidades", "Identidad", "Red Hat", "Remoto", "Software", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-127227"]
territorio: "Internacional"
identificador: "INCIBE-2026-1051"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-keycloak-y-red-hat-single-sign"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1051 de importancia crítica (5 sobre 5).**

## Recursos afectados

Instalaciones que utilizan un proveedor de identidad externo como intermediario de autenticación.

Keycloak 26.8.2. Las notas del proyecto no delimitan el intervalo completo de versiones afectadas.

Red Hat build of Keycloak 26.4 y 26.6, sin la actualización de seguridad correspondiente.

Red Hat Single Sign-On 7.6, sin el parche de seguridad.

## Descripción

Eldar Zeynalli, de GMO Flatt Security, y Gokulnath Rajendran han informado sobre 1 vulnerabilidad de severidad crítica en el inicio de sesión con proveedores de identidad externos. Un atacante remoto con una cuenta válida en uno de esos proveedores podría suplantar a cualquier usuario local, incluidos los administradores del dominio de autenticación, sin conocer su contraseña ni superar su segundo factor de autenticación.

## Solución

Actualizar lo antes posible todas las instancias afectadas, incluidas las imágenes de contenedor.

Keycloak. Instalar la versión 26.8.3 o posterior.

Red Hat build of Keycloak 26.4. Actualizar a 26.4.19 según RHSA-2026:115617 o, para imágenes de contenedor, RHSA-2026:115616.

Red Hat build of Keycloak 26.6. Actualizar a 26.6.10 según RHSA-2026:115628 o, para imágenes de contenedor, RHSA-2026:115627.

Red Hat Single Sign-On 7.6. Actualizar a 7.6.15 según RHSA-2026:115640 o, para OpenShift, RHSA-2026:115641.

Red Hat no identifica una medida temporal que sustituya a la actualización.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127227](https://www.cve.org/CVERecord?id=CVE-2026-127227) | Crítica | No | KEYCLOAK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-keycloak-y-red-hat-single-sign).
