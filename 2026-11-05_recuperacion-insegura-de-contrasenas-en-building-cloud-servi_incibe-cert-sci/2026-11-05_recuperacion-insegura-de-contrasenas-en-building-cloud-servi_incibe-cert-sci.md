---
titulo: "Recuperación insegura de contraseñas en Building Cloud Services de WAGO"
slug: "recuperacion-insegura-de-contrasenas-en-building-cloud-services-de-wago"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-05 00:00:00"
fecha_publicacion_iso: "2026-11-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-18963"]
territorio: "Internacional"
identificador: "INCIBE-2026-839"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/recuperacion-insegura-de-contrasenas-en-building-cloud-services-de-wago"
---


**INCIBE-CERT publicó el 5 de noviembre de 2026 el aviso INCIBE-2026-839 de importancia crítica (5 sobre 5).**

## Recursos afectados

Building Cloud Services, versiones desde 7.19 y anteriores a 7.36.156.

## Descripción

James Paremain ha informado sobre una vulnerabilidad de severidad crítica en Keycloak que afecta a Building Cloud Services de WAGO. WAGO, en coordinación con CERT@VDE, ha publicado su afectación. Un atacante sin autenticar podría restablecer contraseñas sin completar la verificación del correo electrónico y tomar el control de cuentas de usuario.

## Solución

WAGO aplicó la corrección el 26/08/2026 en la versión 7.36.156. El servicio se gestiona y actualiza de forma centralizada, por lo que los clientes no necesitan instalar ninguna actualización.

Revisar la actividad de las cuentas y comprobar si hubo cambios de contraseña inesperados anteriores a la corrección, siguiendo las recomendaciones de WAGO.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-18963](https://www.cve.org/CVERecord?id=CVE-2026-18963) | Crítica | No | WAGO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/recuperacion-insegura-de-contrasenas-en-building-cloud-services-de-wago).
