---
titulo: "Uso de memoria previamente liberada en productos de WatchGuard"
slug: "uso-de-memoria-previamente-liberada-en-productos-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-04 00:00:00"
fecha_publicacion_iso: "2026-11-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Comunicaciones y redes", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-834"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-memoria-previamente-liberada-en-productos-de-watchguard"
---


**INCIBE-CERT publicó el 4 de noviembre de 2026 el aviso INCIBE-2026-834 de importancia crítica (5 sobre 5).**

## Recursos afectados

WatchGuard identifica como potencialmente afectados los siguientes productos que incorporan versiones vulnerables del kernel de Linux:

Fireware OS: 2025.1 y versiones 12.0 o posteriores.

WatchGuard AP: versiones 1.0 o posteriores.

Dimension: versiones 2.0 o posteriores.

## Descripción

WatchGuard ha publicado información sobre una vulnerabilidad crítica de uso de memoria previamente...

## Solución

WatchGuard todavía no identifica versiones corregidas para los tres productos. Consultar el boletín WGSA-2026-0033 e instalar las actualizaciones cuando estén disponibles.

Para Dimension, evaluar con el fabricante el filtrado de paquetes IPv4 con opciones documentado por Ubuntu. Esta medida reduce el riesgo, pero no garantiza impedir toda explotación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-memoria-previamente-liberada-en-productos-de-watchguard).
