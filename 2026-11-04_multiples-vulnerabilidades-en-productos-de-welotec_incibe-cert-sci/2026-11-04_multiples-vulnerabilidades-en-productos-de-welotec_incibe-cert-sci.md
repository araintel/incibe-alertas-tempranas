---
titulo: "Múltiples vulnerabilidades en productos de Welotec"
slug: "multiples-vulnerabilidades-en-productos-de-welotec"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-04 00:00:00"
fecha_publicacion_iso: "2026-11-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-105978", "CVE-2026-105979", "CVE-2026-105980", "CVE-2026-105981", "CVE-2026-105982", "CVE-2026-109161"]
territorio: "Internacional"
identificador: "INCIBE-2026-828"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-welotec"
---


**INCIBE-CERT publicó el 4 de noviembre de 2026 el aviso INCIBE-2026-828 de importancia alta (4 sobre 5).**

## Recursos afectados

TK100, modelos TK102L y TK102W, con firmware anterior a 3.5.116.

TK500-v2, modelos TK525L-v2, TK525L-W-v2, TK525W-v2 y TK535L1-v2, con firmware anterior a 1.0.124.

TK500-v3, modelos TK525L-v3, TK525L-W-G-v3, TK525L-IO-v3, TK525L-W-v3, TK525W-v3 y TK555L-v3, con firmware anterior a 1.0.123.

## Descripción

Welotec en coordinación con CERT@VDE ha publicado 6 vulnerabilidades, 5 de severidad alta y 1 media, en las funciones de administración de sus routers TK. Un atacante remoto con privilegios elevados podría ejecutar comandos como root o provocar una denegación de servicio.

## Solución

Actualizar el firmware a las siguientes versiones o posteriores:

TK100: 3.5.116.

TK500-v2: 1.0.124.

TK500-v3: 1.0.123.

Además, restringir la administración a equipos de confianza y deshabilitar las funciones VPN y Digital I/O que no sean necesarias, siguiendo las recomendaciones del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-105982](https://www.cve.org/CVERecord?id=CVE-2026-105982) | Alta | No | WELOTEC |
| [CVE-2026-105981](https://www.cve.org/CVERecord?id=CVE-2026-105981) | Alta | No | WELOTEC |
| [CVE-2026-105980](https://www.cve.org/CVERecord?id=CVE-2026-105980) | Alta | No | WELOTEC |
| [CVE-2026-105979](https://www.cve.org/CVERecord?id=CVE-2026-105979) | Alta | No | WELOTEC |
| [CVE-2026-105978](https://www.cve.org/CVERecord?id=CVE-2026-105978) | Alta | No | WELOTEC |
| [CVE-2026-109161](https://www.cve.org/CVERecord?id=CVE-2026-109161) | Media | No | WELOTEC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-welotec).
