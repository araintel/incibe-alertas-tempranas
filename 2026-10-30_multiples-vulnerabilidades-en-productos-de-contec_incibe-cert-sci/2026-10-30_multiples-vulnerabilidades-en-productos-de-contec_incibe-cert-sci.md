---
titulo: "Múltiples vulnerabilidades en productos de Contec"
slug: "multiples-vulnerabilidades-en-productos-de-contec"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "PHP", "RCE", "Sistemas de control industrial"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-812"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-contec"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-812 de importancia crítica (5 sobre 5).**

## Recursos afectados

CONPROSYS Linux SDK.

CONPROSYS M2M Controller: CPS-MC341 y CPS-MCS341.

CONPROSYS M2M Gateway: CPS-MG341 y CPS-MGS341.

CONPROSYS PAC: CPS-PC341 y CPS-PCS341.

CONPROSYS Telemetry Device: CPS-TM341.

CAN Converter Unit: CAN-2-USB y CAN-2-WF.

Consultar el boletín del fabricante para identificar el estado de cada producto. El fabricante no ha especificado los rangos completos de versiones afectadas.

## Descripción

Ryan A., de Calif, Amy Burnett, de OpenAI Codex Security, y el equipo de Wiz han informado sobre 2 vulnerabilidades de severidad crítica de PHP, conocidas como PHP2Shell. Contec ha confirmado su impacto en diversos productos. Su explotación podría permitir ejecutar código de forma remota sin autenticación.

## Solución

CAN-2-USB y CAN-2-WF: instalar la versión 2.30 del firmware.

CPS-PC341 y CPS-PCS341: instalar la versión 3.1.0 del firmware, disponible en la página de actualización de Contec.

M2M Controller, M2M Gateway y CONPROSYS Linux SDK: Contec preveía publicar correcciones el 30/10/2026. Consultar su disponibilidad en el boletín del fabricante.

CPS-TM341: la corrección está prevista para el 06/11/2026.

Hasta aplicar las correcciones, restringir el acceso mediante cortafuegos o una red privada de confianza, suspender los servicios accesibles desde el exterior o desconectar los productos afectados de la red cuando proceda.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | CONTEC |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | CONTEC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-contec).
