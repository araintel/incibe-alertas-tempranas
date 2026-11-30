---
titulo: "Verificación incorrecta de la firma criptográfica en Mendix OIDC Provider de Siemens"
slug: "verificacion-incorrecta-de-la-firma-criptografica-en-mendix-oidc-provider-de-siemens"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-30 00:00:00"
fecha_publicacion_iso: "2026-11-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Criptografía", "Gestión de identidades", "Integridad", "Remoto", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-124981"]
territorio: "Internacional"
identificador: "INCIBE-2026-961"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/verificacion-incorrecta-de-la-firma-criptografica-en-mendix-oidc-provider-de"
---


**INCIBE-CERT publicó el 30 de noviembre de 2026 el aviso INCIBE-2026-961 de importancia crítica (5 sobre 5).**

## Recursos afectados

Mendix OIDC Provider compatible con Mendix 9, en versiones anteriores a 4.3.0.

Mendix OIDC Provider compatible con Mendix 10 o Mendix 11, en versiones anteriores a 6.0.0.

## Descripción

Siemens ha publicado 1 vulnerabilidad de severidad crítica en Mendix OIDC Provider. Un atacante remoto sin autenticar que obtuviera el identificador de un token activo podría suplantar al usuario y acceder a los recursos de la aplicación con los permisos de su sesión.

## Solución

Para Mendix 9, actualizar el módulo a Mendix OIDC Provider 4.3.0 o posterior.

Para Mendix 10 y 11, actualizar el módulo a Mendix OIDC Provider 6.0.0 o posterior.

Siemens recomienda además que cada servidor de recursos valide por sí mismo la firma criptográfica de los JWT recibidos antes de aceptarlos, incluso cuando consulte al proveedor OIDC para comprobar su validez.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-124981](https://www.cve.org/CVERecord?id=CVE-2026-124981) | Crítica | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/verificacion-incorrecta-de-la-firma-criptografica-en-mendix-oidc-provider-de).
