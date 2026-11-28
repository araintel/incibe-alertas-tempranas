---
titulo: "Múltiples vulnerabilidades en SMA 1000 de SonicWall"
slug: "multiples-vulnerabilidades-en-sma-1000-de-sonicwall"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Inyección", "Path Traversal", "RCE", "SSRF", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-102255", "CVE-2026-102256", "CVE-2026-102257"]
territorio: "Internacional"
identificador: "INCIBE-2026-713"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sma-1000-de-sonicwall"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-713 de importancia crítica (5 sobre 5).**

## Recursos afectados

SonicWall SMA 1000, incluidos los modelos 6210, 7210 y 8200v, con las siguientes versiones:

12.4.3-03526 y anteriores;

12.5.0-02952 y anteriores.

## Descripción

SonicWall ha publicado 4 vulnerabilidades: una de severidad crítica, 2 de severidad alta y una de severidad media que, en caso de ser explotadas, podrían permitir realizar solicitudes desde el dispositivo hacia sistemas internos, ejecutar comandos, escribir archivos fuera de los directorios autorizados, ejecutar código o realizar ataques Cross-Site Scripting (XSS).

## Solución

Actualizar SMA 1000 a una de las siguientes versiones:

12.4.3-03670 o posterior;

12.5.0-03082 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-102255](https://www.cve.org/CVERecord?id=CVE-2026-102255) | Crítica | No | SONICWALL |
| [CVE-2026-102256](https://www.cve.org/CVERecord?id=CVE-2026-102256) | Alta | No | SONICWALL |
| [CVE-2026-102257](https://www.cve.org/CVERecord?id=CVE-2026-102257) | Alta | No | SONICWALL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sma-1000-de-sonicwall).
