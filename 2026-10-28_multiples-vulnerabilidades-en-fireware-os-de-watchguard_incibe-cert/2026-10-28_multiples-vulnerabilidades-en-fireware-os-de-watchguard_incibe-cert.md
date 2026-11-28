---
titulo: "Múltiples vulnerabilidades en Fireware OS de WatchGuard"
slug: "multiples-vulnerabilidades-en-fireware-os-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Vulnerabilidad"]
cve: ["CVE-2026-103593", "CVE-2026-103594", "CVE-2026-112709", "CVE-2026-112710", "CVE-2026-93857", "CVE-2026-93865", "CVE-2026-93866"]
territorio: "Internacional"
identificador: "INCIBE-2026-798"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-fireware-os-de-watchguard"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-798 de importancia crítica (5 sobre 5).**

## Recursos afectados

Fireware OS en dispositivos Firebox:

Versiones desde 2025.1 y anteriores a 2026.4.

Versiones desde 12.0 y anteriores a 12.12.4.

Para los modelos T15 y T35: versiones desde 12.0 y anteriores a 12.5.22.

[CVE-2026-103594](https://www.cve.org/CVERecord?id=CVE-2026-103594) afecta específicamente a las versiones desde 2026.2 y anteriores a 2026.4, y desde 12.12 y anteriores a 12.12.4, en equipos configurados como FireCloud Gateway.

## Descripción

El equipo WatchGuard AI Security Research y Laurent Gaffie, de secorizon.com, han informado sobre 7 vulnerabilidades en Fireware OS, 6 de severidad crítica y 1 alta. Su explotación podría permitir ejecutar código arbitrario, realizar acciones administrativas sin autenticación, corromper memoria o provocar una denegación de servicio, según la configuración del equipo.

## Solución

Actualizar Fireware OS a la versión correspondiente:

2026.4 para la línea 2025/2026.

12.12.4 para la línea 12.x.

12.5.22 para los modelos T15 y T35.

Las correcciones se detallan en los boletines del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-103594](https://www.cve.org/CVERecord?id=CVE-2026-103594) | Crítica | No | WATCHGUARD |
| [CVE-2026-112710](https://www.cve.org/CVERecord?id=CVE-2026-112710) | Crítica | No | WATCHGUARD |
| [CVE-2026-112709](https://www.cve.org/CVERecord?id=CVE-2026-112709) | Crítica | No | WATCHGUARD |
| [CVE-2026-93865](https://www.cve.org/CVERecord?id=CVE-2026-93865) | Crítica | No | WATCHGUARD |
| [CVE-2026-93857](https://www.cve.org/CVERecord?id=CVE-2026-93857) | Crítica | No | WATCHGUARD |
| [CVE-2026-93866](https://www.cve.org/CVERecord?id=CVE-2026-93866) | Crítica | No | WATCHGUARD |
| [CVE-2026-103593](https://www.cve.org/CVERecord?id=CVE-2026-103593) | Alta | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-fireware-os-de-watchguard).
