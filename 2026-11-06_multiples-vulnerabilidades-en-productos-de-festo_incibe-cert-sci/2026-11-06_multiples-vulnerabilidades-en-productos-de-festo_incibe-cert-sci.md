---
titulo: "[Actualización 06/11/2026] Múltiples vulnerabilidades en productos de Festo"
slug: "actualizacion-06-11-2026-multiples-vulnerabilidades-en-productos-de-festo"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-06 00:00:00"
fecha_publicacion_iso: "2026-11-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-817"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-festo-0"
---


**INCIBE-CERT publicó el 6 de noviembre de 2026 el aviso INCIBE-2026-817 de importancia crítica (5 sobre 5).**

## Recursos afectados

[Actualización 06/11/2026]

FactoryViews 1.12.0 y 1.12.1. Instalar el parche 1.12.2 desde la sección Versions del panel de control de FactoryViews.

FactoryViews anterior a 1.12. Actualizar primero a la versión 1.12 y aplicar después el parche 1.12.2 desde el panel de control.

MES4: todas las versiones desplegadas con xampp.

## Descripción

Festo ha publicado un aviso sobre 2 vulnerabilidades de severidad crítica de PHP, integrado en FactoryViews y en instalaciones de MES4 con xampp, que podrían permitir ejecutar código remoto en el sistema anfitrión.

## Solución

Actualizar FactoryViews a 1.13.0.

Para MES4 con xampp no hay corrección disponible; aplicar las medidas del fabricante:

Para [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618), establecer memory_limit=-1 en php.ini.

Para [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619), establecer session.upload_progress.enabled=0 en php.ini y añadir MaxConnectionsPerChild 1 al final de httpd-xampp.conf. Esta última medida perjudica significativamente el rendimiento.

Restringir mediante el cortafuegos de Windows las comunicaciones con httpd.exe a los paneles HMI de las estaciones manuales autorizadas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | FESTO |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | FESTO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-festo-0).
