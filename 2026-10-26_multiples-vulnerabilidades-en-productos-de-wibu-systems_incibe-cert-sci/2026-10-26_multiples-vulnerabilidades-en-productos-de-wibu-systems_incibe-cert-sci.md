---
titulo: "Múltiples vulnerabilidades en productos de Wibu-Systems"
slug: "multiples-vulnerabilidades-en-productos-de-wibu-systems"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-783"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wibu-systems"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-783 de importancia crítica (5 sobre 5).**

## Recursos afectados

CodeMeter License Central y sus extensiones PHP WebDepot, Gateways, Portal y Connectors, en instalaciones sin parchear de las ramas 4.x, 5.0, 5.1 y 5.2.

CodeMeter Runtime y WibuKey no están afectados.

## Descripción

Wibu-Systems ha publicado un aviso sobre 2 vulnerabilidades críticas de PHP que afectan a CodeMeter License Central y sus extensiones y podrían permitir ejecutar código de forma remota.

## Solución

CodeMeter License Central 5.2: actualizar a 5.2.2.

Ramas 5.0 y 5.1: ejecutar PHP-Patch Update Installer siguiendo PHP Patch Manual. En 5.1 se proporcionan imágenes 5.1.2; el instalador también debe ejecutarse si ya se utiliza esa versión.

Rama 4.x: aplicar los parches aprobados de Ubuntu Pro ESM o migrar siguiendo las instrucciones del fabricante.

Actualizar WebDepot a 24.09g y CodeMeter License Portal a 25.09a o 26.09a, según la rama.

Extensiones en servidor propio: actualizar PHP a 8.2.35, 8.3.36 o 8.4.27. PHP 8.5 no es compatible.

Consultar las instrucciones de instalación y comprobar las personalizaciones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | Wibu-Systems |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | Wibu-Systems |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wibu-systems).
