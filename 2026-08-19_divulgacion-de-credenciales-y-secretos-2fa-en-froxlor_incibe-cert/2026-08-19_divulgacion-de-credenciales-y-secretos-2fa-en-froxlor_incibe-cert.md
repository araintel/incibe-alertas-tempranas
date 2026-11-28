---
titulo: "Divulgación de credenciales y secretos 2FA en Froxlor"
slug: "divulgacion-de-credenciales-y-secretos-2fa-en-froxlor"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-19 00:00:00"
fecha_publicacion_iso: "2026-08-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Autenticación", "Aviso", "Contraseña", "Control de acceso", "Divulgación de información", "Gestión de identidades", "Vulnerabilidad"]
cve: ["CVE-2026-62988"]
territorio: "Internacional"
identificador: "INCIBE-2026-565"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/divulgacion-de-credenciales-y-secretos-2fa-en-froxlor"
---


**INCIBE-CERT publicó el 19 de agosto de 2026 el aviso INCIBE-2026-565 de importancia crítica (5 sobre 5).**

## Recursos afectados

Froxlor en versiones anteriores a 2.3.8.

## Descripción

Froxlor ha publicado 1 vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante autenticado con acceso a determinadas funcionalidades de la API obtener información sensible de las cuentas, incluyendo hashes de contraseñas y secretos TOTP utilizados para la autenticación multifactor (2FA), lo que podría facilitar el compromiso de cuentas y el acceso no autorizado.

## Solución

El fabricante recomienda actualizar a la versión 2.3.8 que corrige la vulnerabilidad.

Además, debido a la posible exposición de secretos TOTP, se recomienda considerar el restablecimiento o rotación de la autenticación 2FA de aquellas cuentas cuyos secretos pudieran haber sido expuestos mediante las respuestas de las API vulnerables.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-62988](https://www.cve.org/CVERecord?id=CVE-2026-62988) | Crítica | No | Froxlor |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/divulgacion-de-credenciales-y-secretos-2fa-en-froxlor).
