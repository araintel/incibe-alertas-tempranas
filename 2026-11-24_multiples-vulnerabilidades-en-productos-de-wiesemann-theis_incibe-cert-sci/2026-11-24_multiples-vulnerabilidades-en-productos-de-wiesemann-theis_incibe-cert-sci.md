---
titulo: "Múltiples vulnerabilidades en productos de Wiesemann & Theis"
slug: "multiples-vulnerabilidades-en-productos-de-wiesemann-theis"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-24 00:00:00"
fecha_publicacion_iso: "2026-11-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Disponibilidad", "Industria", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-941"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wiesemann-theis"
---


**INCIBE-CERT publicó el 24 de noviembre de 2026 el aviso INCIBE-2026-941 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los siguientes equipos están expuestos cuando tienen habilitado el servidor web integrado y ejecutan una versión vulnerable de PHP:

FTP Data Station 3 (50543): firmware anterior a 1.31.

Motherbox (50504): firmware anterior a 1.51. La tabla de afectados lo denomina Motherbox 4 y el fabricante distribuye la actualización de esa referencia como Motherbox 3.

pure.box 3 (50518), pure.box 3 USB (50519), pure.box 3 Serial (50520) y pure.box 3 Serial / USB (50521): firmware anterior a 1.84.

pure.box 5 2xNW (50525): firmware anterior a 2.00.

## Descripción

Wiesemann & Theis, en coordinación con CERT@VDE, ha publicado 2 vulnerabilidades de severidad crítica en el intérprete de PHP que incorporan sus controladores. Un atacante remoto que alcanzase el servidor web integrado podría ejecutar código con los permisos del proceso PHP, modificar datos de la aplicación o interrumpir funciones del equipo.

## Solución

Motherbox, referencia 50504: instalar la versión 1.51. Utilizar la referencia del equipo para identificar la descarga.

pure.box 3 y sus variantes USB y Serial: instalar la versión 1.84. Para pure.box 5 2xNW, instalar la versión 2.00.

FTP Data Station 3, referencia 50543: el CSAF identifica 1.31 como corregida y el boletín recomienda 1.32. La página de descarga consultada ofrece 1.31 beta. Confirmar con el fabricante la disponibilidad de 1.32 para el equipo antes de programar la actualización.

Mientras se aplica la corrección, deshabilitar el servidor web integrado desde la administración del dispositivo. Consultar la correspondencia entre modelos y versiones en el documento CSAF del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | WIESEMANN & THEIS |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | WIESEMANN & THEIS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wiesemann-theis).
