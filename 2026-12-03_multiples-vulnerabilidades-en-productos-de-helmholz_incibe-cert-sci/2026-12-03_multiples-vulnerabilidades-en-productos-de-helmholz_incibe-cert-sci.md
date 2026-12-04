---
titulo: "Múltiples vulnerabilidades en productos de Helmholz"
slug: "multiples-vulnerabilidades-en-productos-de-helmholz"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-03 00:00:00"
fecha_publicacion_iso: "2026-12-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Configuración", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "Path Traversal", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-60047", "CVE-2026-60048", "CVE-2026-60049", "CVE-2026-60051", "CVE-2026-60052"]
territorio: "Internacional"
identificador: "INCIBE-2026-978"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-helmholz-4"
---


**INCIBE-CERT publicó el 3 de diciembre de 2026 el aviso INCIBE-2026-978 de importancia crítica (5 sobre 5).**

## Recursos afectados

REX200 y REX250, con firmware desde la versión 6.0.0 hasta las anteriores a la 9.0.0.

## Descripción

Helmholz, en coordinación con CERT@VDE, ha publicado 6 vulnerabilidades en los routers industriales REX200 y REX250, 1 de severidad crítica, 4 altas y 1 media. Un atacante remoto sin autenticar podría modificar la configuración del equipo mediante el fallo crítico. Según el fallo explotado, también podría ejecutar comandos o acceder a archivos si dispone de privilegios elevados, o provocar un reinicio a través de la sesión de un usuario.

## Solución

Actualizar el firmware de los equipos REX200 y REX250 a la versión 9.0.0, indicada por Helmholz en las recomendaciones del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-60051](https://www.cve.org/CVERecord?id=CVE-2026-60051) | Crítica | No | HELMHOLZ |
| [CVE-2026-60047](https://www.cve.org/CVERecord?id=CVE-2026-60047) | Alta | No | HELMHOLZ |
| [CVE-2026-60048](https://www.cve.org/CVERecord?id=CVE-2026-60048) | Alta | No | HELMHOLZ |
| [CVE-2026-60049](https://www.cve.org/CVERecord?id=CVE-2026-60049) | Alta | No | HELMHOLZ |
| [CVE-2026-60052](https://www.cve.org/CVERecord?id=CVE-2026-60052) | Alta | No | HELMHOLZ |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-helmholz-4).
