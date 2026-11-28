---
titulo: "[Actualización 03/11/2026] Escritura fuera de límites en productos de Palo Alto Networks"
slug: "actualizacion-03-11-2026-escritura-fuera-de-limites-en-productos-de-palo-alto-networks"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-03 00:00:00"
fecha_publicacion_iso: "2026-11-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-793"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-productos-de-palo-alto-networks"
---


**INCIBE-CERT publicó el 3 de noviembre de 2026 el aviso INCIBE-2026-793 de importancia crítica (5 sobre 5).**

## Recursos afectados

PAN-OS en cortafuegos PA-Series y VM-Series:12.2: versiones anteriores a 12.2.4-h1.

12.1: versiones anteriores a 12.1.4-h13, 12.1.7-h11 o 12.1.10-h3, según la línea de mantenimiento.

11.2: desde 11.2.4 y anteriores a 11.2.4-h23, 11.2.7-h23, 11.2.10-h17, 11.2.13-h4 o 11.2.16-h1, según la línea de mantenimiento.

Prisma Cloud - Application Security Transporter Client: versiones anteriores a 0.2.9.

En PAN-OS, la exposición requiere inspección Brotli y descifrado TLS/SSL activados en el plano de datos. Panorama y PAN-OS 11.1 y 10.2 no están afectados.

## Descripción

Khai Tran y Sylvie Mayer, de OpenAI Codex Security, han informado sobre una vulnerabilidad en el decodificador Brotli que podría permitir a un atacante remoto sin autenticación revelar información, provocar una denegación de servicio o ejecutar código arbitrario.

## Solución

Actualizar, según la línea utilizada, a:

PAN-OS 12.2.4-h1.

PAN-OS 12.1.7-h11.

PAN-OS 11.2.10-h17.

Prisma Cloud - Application Security Transporter Client 0.2.9.

[Actualización 28/10/2026]

Ya están disponibles las siguientes correcciones adicionales de PAN-OS:

11.2.7-h23.

11.2.13-h4.

11.2.16-h1.

Actualizar a la versión corregida correspondiente a la línea de mantenimiento utilizada.

Permanecen previstas PAN-OS 12.1.4-h13 para el 29/10/2026, y PAN-OS 12.1.10-h3 y 11.2.4-h23 para el 30/10/2026. Estas fechas son estimaciones; comprobar su disponibilidad en el boletín del fabricante.

La versión 11.2.10-h16 corrige PHP, pero requiere actualizar a 11.2.10-h17 para corregir también Brotli.

Como mitigación provisional, deshabilitar Brotli mediante set system setting brotli-encoding disable. Verificar con show system setting brotli que aparezca Enabled: no.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | PALO ALTO NETWORKS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-productos-de-palo-alto-networks).
