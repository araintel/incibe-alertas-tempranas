---
titulo: "Desbordamiento de búfer basado en montículo en NX-OS Software de Cisco"
slug: "desbordamiento-de-bufer-basado-en-monticulo-en-nx-os-software-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-13 00:00:00"
fecha_publicacion_iso: "2026-10-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "RCE"]
cve: ["CVE-2026-76471"]
territorio: "Internacional"
identificador: "INCIBE-2026-731"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-basado-en-monticulo-en-nx-os-software-de-cisco"
---


**INCIBE-CERT publicó el 13 de octubre de 2026 el aviso INCIBE-2026-731 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones vulnerables de Cisco NX-OS Software en los siguientes productos:

Cisco Nexus 3000 Series Switches con la función NX-API habilitada;

Cisco Nexus 9000 Series Switches funcionando en modo NX-OS independiente y con NX-API habilitada;

Cisco UCS 6300 Series Fabric Interconnects.

La función NX-API está deshabilitada de forma predeterminada en los switches Nexus 3000 y 9000. En UCS 6300, la explotación requiere credenciales válidas con privilegios reducidos.

## Descripción

Cisco ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto no autenticado ejecutar código arbitrario con privilegios de root o provocar una denegación de servicio (DoS).

## Solución

Actualizar Cisco NX-OS Software a una versión corregida utilizando Cisco Software Checker para determinar la primera versión disponible para cada plataforma.

Para Cisco UCS 6300 Series Fabric Interconnects:

versiones 4.2 y anteriores: migrar a una versión corregida;

versión 4.3: actualizar a 4.3(6j) o posterior.

No existen soluciones alternativas. Cisco ha publicado un escudo Live Protect como mitigación temporal para NX-OS Software, pero recomienda instalar una actualización corregida.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76471](https://www.cve.org/CVERecord?id=CVE-2026-76471) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-basado-en-monticulo-en-nx-os-software-de-cisco).
