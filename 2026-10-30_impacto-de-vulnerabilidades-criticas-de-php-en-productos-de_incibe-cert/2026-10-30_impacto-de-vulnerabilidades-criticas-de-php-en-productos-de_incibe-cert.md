---
titulo: "[Actualización 30/10/2026] Impacto de vulnerabilidades críticas de PHP en productos de Palo Alto Networks"
slug: "actualizacion-30-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Explotación", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-115560"]
territorio: "Internacional"
identificador: "INCIBE-2026-775"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-775 de importancia crítica (5 sobre 5).**

## Recursos afectados

[Actualización 26/10/2026]

La afectación corresponde a PAN-OS en cortafuegos PA-Series y VM-Series y en Panorama, tanto virtual como M-Series, en las ramas 12.2, 12.1, 11.2, 11.1 y 10.2 anteriores a las correcciones correspondientes.

WildFire Appliance WF-500 y WF-500-B no están afectados.

En PAN-OS, la afectación se limita a la interfaz web de administración, incluidos HTTPS y XML API. Las interfaces del plano de datos están afectadas si tienen asociado un perfil de administración.

## Descripción

[Actualización 26/10/2026]

Palo Alto Networks ha actualizado su evaluación de PHP2Shell y confirma la afectación de PAN-OS y Panorama.

El fabricante también indica que [CVE-2026-115560](https://www.cve.org/CVERecord?id=CVE-2026-115560) no afecta a PAN-OS ni Panorama, al no utilizar la configuración implicada.

Para estos productos, el fabricante describe un impacto en la disponibilidad y asigna una severidad alta. La clasificación crítica del aviso corresponde a las vulnerabilidades originales de PHP.

[Actualización 30/10/2026]

Palo Alto Networks confirma explotación activa contra interfaces de gestión de PAN-OS expuestas a Internet. El fabricante valora el impacto en sus productos como crítico. La explotación podría afectar a la confidencialidad, integridad y disponibilidad de los sistemas.

## Solución

[Actualización 26/10/2026]

Ya están disponibles las siguientes correcciones de PAN-OS, aplicables también a Panorama:

11.2.10-h16.

11.1.4-h38.

11.1.6-h40.

11.1.10-h36.

11.1.13-h16.

11.1.16-h4.

10.2.18-h13.

[Actualización 30/10/2026]

El fabricante ha publicado nuevas versiones corregidas de PAN-OS, aplicables también a Panorama:

12.2: 12.2.4-h1.

12.1: 12.1.4-h13, 12.1.7-h11 y 12.1.10-h3.

11.2: 11.2.4-h23, 11.2.7-h23, 11.2.13-h4 y 11.2.16-h1.

11.1: 11.1.7-h12.

10.2: 10.2.7-h39, 10.2.10-h42, 10.2.13-h27 y 10.2.16-h12.

Estas correcciones se añaden a las ya indicadas. Instalar la versión correspondiente a la rama utilizada y consultar la matriz del fabricante. Las versiones antiguas sin soporte deben actualizarse a una versión corregida y compatible.

La versión 11.2.10-h16 corrige los fallos de PHP, pero no la vulnerabilidad de Brotli; para corregir ambas, el fabricante indica 11.2.10-h17.

Consultar también las firmas de protección y las versiones de Applications and Threats indicadas por el fabricante.

Retirar el acceso público a las interfaces de administración y restringirlo a direcciones IP internas de confianza. La protección mediante Threat Prevention requiere configurar la inspección del tráfico de administración según las instrucciones del fabricante. Ante indicios de compromiso, revisar los equipos afectados y preservar las evidencias necesarias para la investigación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | Si | PALO ALTO NETWORKS |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | Si | PALO ALTO NETWORKS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks).
