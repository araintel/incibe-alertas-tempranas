---
titulo: "Múltiples vulnerabilidades en AuthPoint Gateway de WatchGuard"
slug: "multiples-vulnerabilidades-en-authpoint-gateway-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-05 00:00:00"
fecha_publicacion_iso: "2026-11-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Vulnerabilidad"]
cve: ["CVE-2026-121638", "CVE-2026-121639", "CVE-2026-121640"]
territorio: "Internacional"
identificador: "INCIBE-2026-840"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-authpoint-gateway-de-watchguard"
---


**INCIBE-CERT publicó el 5 de noviembre de 2026 el aviso INCIBE-2026-840 de importancia crítica (5 sobre 5).**

## Recursos afectados

AuthPoint Authentication Gateway, versiones desde 1.0 y anteriores a 7.6.0.

[CVE-2026-121639](https://www.cve.org/CVERecord?id=CVE-2026-121639): afecta a instalaciones configuradas con un proveedor LDAP o Active Directory.

[CVE-2026-121638](https://www.cve.org/CVERecord?id=CVE-2026-121638): afecta a instalaciones configuradas con un recurso RADIUS, LDAP o ADFS.

## Descripción

El equipo WatchGuard AI Security Research ha informado sobre 3 vulnerabilidades de severidad crítica en AuthPoint Gateway. Podrían permitir interrumpir la autenticación, interceptar y modificar comunicaciones con proveedores locales de autenticación o realizar acciones administrativas no autorizadas.

## Solución

Actualizar AuthPoint Authentication Gateway a la versión 7.6.0, según el boletín del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-121639](https://www.cve.org/CVERecord?id=CVE-2026-121639) | Crítica | No | WATCHGUARD |
| [CVE-2026-121638](https://www.cve.org/CVERecord?id=CVE-2026-121638) | Crítica | No | WATCHGUARD |
| [CVE-2026-121640](https://www.cve.org/CVERecord?id=CVE-2026-121640) | Crítica | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-authpoint-gateway-de-watchguard).
