---
titulo: "Inyección de comandos en Tenable Identity Exposure de Tenable"
slug: "inyeccion-de-comandos-en-tenable-identity-exposure-de-tenable"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-09 00:00:00"
fecha_publicacion_iso: "2026-10-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-106126"]
territorio: "Internacional"
identificador: "INCIBE-2026-724"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-comandos-en-tenable-identity-exposure-de-tenable"
---


**INCIBE-CERT publicó el 9 de octubre de 2026 el aviso INCIBE-2026-724 de importancia crítica (5 sobre 5).**

## Recursos afectados

Tenable Identity Exposure SaaS, versión 3.125.0 y anteriores.

## Descripción

Takumi Ito ha informado sobre una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante autenticado con privilegios reducidos ejecutar comandos arbitrarios con permisos de SYSTEM en el controlador principal de dominio.

## Solución

Actualizar Tenable Identity Exposure SaaS a la versión 3.126.0 o posterior.

Para corregir completamente la vulnerabilidad, después de actualizar se debe desinstalar Active Directory Events Listener ejecutando Register-TenableIOA.ps1 -Uninstall y volver a instalar este componente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-106126](https://www.cve.org/CVERecord?id=CVE-2026-106126) | Crítica | No | TENABLE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-comandos-en-tenable-identity-exposure-de-tenable).
