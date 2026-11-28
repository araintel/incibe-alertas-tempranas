---
titulo: "[Actualización 23/10/2026] Impacto de vulnerabilidades críticas de PHP en productos Fortinet"
slug: "actualizacion-23-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-23 00:00:00"
fecha_publicacion_iso: "2026-10-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-769"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-fortinet"
---


**INCIBE-CERT publicó el 23 de octubre de 2026 el aviso INCIBE-2026-769 de importancia crítica (5 sobre 5).**

## Recursos afectados

[Actualización 06/11/2026]

FortiSOAR local y FortiSOAR PaaS

8.0.0.

7.6.0 a 7.6.7.

7.5.0 a 7.5.4.

Todas las versiones de las ramas 7.4 y 7.3.

FortiSOAR local también está afectado en todas las versiones de las ramas 7.2 y 7.0.

FortiDDoS sigue bajo investigación. Entre los productos evaluados, Fortinet ha descartado la afectación de FortiADC, FortiADC Manager, FortiDDoS-F, FortiSIEM, FortiMonitor, FortiEndpoint y FortiGuard.

## Descripción

Fortinet está evaluando el impacto de dos vulnerabilidades críticas en el núcleo de PHP. Ambas podrían permitir la ejecución remota de código.

watchTowr informa de intentos de explotación activa de ambas vulnerabilidades en PHP. Este dato no confirma que se estén explotando productos Fortinet; el impacto en dichos productos continúa bajo investigación.

[Actualización 06/11/2026]

Fortinet ha publicado la revisión del 05/11/2026 del boletín FG-IR-26-186, que identifica FortiSOAR y FortiSOAR PaaS como afectados por [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) y [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619). El fabricante valora el impacto en estos productos como de severidad media.

## Solución

Para productos Fortinet, consultar el aviso FG-IR-26-186 y aplicar las actualizaciones que publique el fabricante para cada producto afectado.

Para instalaciones independientes de PHP, actualizar a las versiones corregidas de la rama correspondiente: 8.2.35, 8.3.36, 8.4.27 o 8.5.12.

[Actualización 06/11/2026]

Rama 8.0. Actualizar a 8.0.1 o posterior.

Ramas 7.6 y 7.5. Fortinet prevé las versiones corregidas 7.6.8 y 7.5.5, respectivamente.

Ramas 7.4 y 7.3, y ramas 7.2 y 7.0 de FortiSOAR local. Migrar a una versión corregida.

Fortinet facilita parches para las siguientes versiones de FortiSOAR y FortiSOAR PaaS:

FortiSOAR 8.0.0, parche de seguridad 2.

FortiSOAR 7.6.7, parche de seguridad 1.

FortiSOAR 7.5.4, parche de seguridad 1.

Fortinet ha aplicado la corrección de forma centralizada en los cuatro servicios de análisis forense de FortiClient Cloud enumerados en el boletín.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No definido | Fortinet |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No definido | Fortinet |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-fortinet).
