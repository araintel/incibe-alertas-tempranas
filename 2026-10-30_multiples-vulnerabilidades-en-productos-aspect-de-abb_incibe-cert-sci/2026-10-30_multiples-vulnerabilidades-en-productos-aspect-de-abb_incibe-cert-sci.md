---
titulo: "Múltiples vulnerabilidades en productos ASPECT de ABB"
slug: "multiples-vulnerabilidades-en-productos-aspect-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-811"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-aspect-de-abb"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-811 de importancia crítica (5 sobre 5).**

## Recursos afectados

ASPECT-Enterprise (ASP-ENT-x): versión 3.09.00 en AlmaLinux 9.5 y versiones 3.09.00 y anteriores en CentOS 6 o 7.

NEXUS Series (NEXUS-3-x): versión 3.09.00 en AlmaLinux 9.5.

NEXUS Series (NEX-2x y NEXUS-3-x): versiones 3.09.00 y anteriores en CentOS 6 o 7.

MATRIX Series (MAT-x): versiones 3.09.00 y anteriores, con cualquier sistema operativo.

## Descripción

Ryan A., de Calif, Amy Burnett, de OpenAI Codex Security, y el equipo de Wiz han informado sobre 2...

## Solución

ABB indica que todavía no dispone de una actualización que resuelva completamente las vulnerabilidades. Prevé una versión posterior a 3.09.00 para los productos compatibles basados en AlmaLinux 9.5.

Para ASPECT-Enterprise con CentOS 6 o 7 y NEXUS-3-x con CentOS 7, recomienda sustituir la versión afectada por la nueva versión basada en AlmaLinux 9.5 cuando esté disponible.

El fabricante no prevé medidas correctoras para NEXUS Series con CentOS 6 ni para MATRIX Series. Hasta disponer de una solución aplicable, seguir las medidas del boletín de ABB:

Detener y desconectar de Internet los productos ASPECT expuestos directamente, también mediante redirección de puertos NAT.

Situar los equipos tras un cortafuegos y separar las redes de automatización del resto de redes.

Si se requiere acceso remoto, utilizar una VPN actualizada y configurada de forma segura.

Cambiar las credenciales predeterminadas y mantener actualizado el firmware disponible.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | ABB |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-aspect-de-abb).
