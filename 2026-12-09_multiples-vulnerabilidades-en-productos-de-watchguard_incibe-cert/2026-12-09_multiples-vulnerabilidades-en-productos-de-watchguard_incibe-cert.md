---
titulo: "Múltiples vulnerabilidades en productos de WatchGuard"
slug: "multiples-vulnerabilidades-en-productos-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Cortafuego", "Desbordamiento", "RCE", "SSRF", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-103596", "CVE-2026-129093", "CVE-2026-129112", "CVE-2026-129183", "CVE-2026-129184", "CVE-2026-129189", "CVE-2026-133164", "CVE-2026-142511", "CVE-2026-93887"]
territorio: "Internacional"
identificador: "INCIBE-2026-996"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-watchguard"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-996 de importancia crítica (5 sobre 5).**

## Recursos afectados

Fireware OS desde 2025.1 hasta versiones anteriores a 2026.5 y desde 12.0 hasta versiones anteriores a 12.12.5 en los equipos de las ramas generales.

Firebox T15 y T35 con Fireware OS desde 12.0 y anterior a 12.5.23. Para [CVE-2026-129183](https://www.cve.org/CVERecord?id=CVE-2026-129183), el fabricante incluye todas las versiones desde 12.0 en estos modelos cuando se usa administración centralizada.

WatchGuard System Manager desde 12.0 y anterior a 2026.5.

## Descripción

WatchGuard AI Security Research, Laurent Gaffie y Ozgun Kultekin han informado sobre 9 vulnerabilidades de severidad crítica en Fireware OS y WatchGuard System Manager. Un atacante podría eludir la autenticación, obtener claves, crear un superadministrador, acceder a redes internas o ejecutar código con privilegios de root.

## Solución

Instalar Fireware OS 2026.5 o 12.12.5 según la rama y actualizar WatchGuard System Manager a 2026.5.

En los Firebox T15 y T35, instalar 12.5.23 para los fallos cubiertos. Para [CVE-2026-129183](https://www.cve.org/CVERecord?id=CVE-2026-129183), WatchGuard no identifica una versión corregida en estos 2 modelos. Revisar si usan administración centralizada y consultar con soporte las opciones de protección o sustitución.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-103596](https://www.cve.org/CVERecord?id=CVE-2026-103596) | Crítica | No | WATCHGUARD |
| [CVE-2026-93887](https://www.cve.org/CVERecord?id=CVE-2026-93887) | Crítica | No | WATCHGUARD |
| [CVE-2026-129093](https://www.cve.org/CVERecord?id=CVE-2026-129093) | Crítica | No | WATCHGUARD |
| [CVE-2026-129112](https://www.cve.org/CVERecord?id=CVE-2026-129112) | Crítica | No | WATCHGUARD |
| [CVE-2026-129183](https://www.cve.org/CVERecord?id=CVE-2026-129183) | Crítica | No | WATCHGUARD |
| [CVE-2026-129184](https://www.cve.org/CVERecord?id=CVE-2026-129184) | Crítica | No | WATCHGUARD |
| [CVE-2026-129189](https://www.cve.org/CVERecord?id=CVE-2026-129189) | Crítica | No | WATCHGUARD |
| [CVE-2026-133164](https://www.cve.org/CVERecord?id=CVE-2026-133164) | Crítica | No | WATCHGUARD |
| [CVE-2026-142511](https://www.cve.org/CVERecord?id=CVE-2026-142511) | Crítica | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-watchguard).
