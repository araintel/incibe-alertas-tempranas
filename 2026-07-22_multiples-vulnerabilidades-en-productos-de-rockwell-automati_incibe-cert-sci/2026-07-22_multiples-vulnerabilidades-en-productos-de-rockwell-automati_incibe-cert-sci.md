---
titulo: "Múltiples vulnerabilidades en productos de Rockwell Automation"
slug: "multiples-vulnerabilidades-en-productos-de-rockwell-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-22 00:00:00"
fecha_publicacion_iso: "2026-07-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Autenticación", "Aviso", "Código arbitrario", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Fabricante de hardware", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-10573", "CVE-2026-10714", "CVE-2026-9108", "CVE-2026-9127", "CVE-2026-9128", "CVE-2026-9140"]
territorio: "Internacional"
identificador: "INCIBE-2026-502"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-13"
---


**INCIBE-CERT publicó el 22 de julio de 2026 el aviso INCIBE-2026-502 de importancia alta (4 sobre 5).**

## Recursos afectados

FactoryTalk Services Platform (FactoryTalk Directory - FTSP) 6.60.

1718/1719 Ex I/O 3.011.

1734 POINT I/O 3.023.

Studio 5000 Logix Designer:V36.00;

V35.00–V35.01;

V34.00–V34.03;

V33.00–V33.03;

V32.00–V32.04.

## Descripción

Rockwell Automation en coordinación con CISA ha reportado 6 vulnerabilidades: 5 de severidad alta y 1 de severidad media que afectan a distintos productos de automatización industrial. Su explotación podría permitir la suplantación de usuarios autorizados, la ejecución arbitraria de código, la modificación no autorizada de configuraciones o provocar condiciones de denegación de servicio (DoS), comprometiendo la disponibilidad e integridad de los sistemas afectados.

## Solución

Rockwell Automation ha publicado actualizaciones y medidas de mitigación para cada uno de los productos afectados:

FactoryTalk Services Platform: aplicar el parche RAID 1158263, el February 2026 Patch Roll-up o una versión posterior.

1718/1719 Ex I/O: actualizar a la versión 3.012 o posterior.

1734 POINT I/O: migrar al módulo 5034-OB8.

Studio 5000 Logix Designer:[CVE-2026-9108](https://www.cve.org/CVERecord?id=CVE-2026-9108): versiones 37.00, 36.01, 35.02, 34.04, 33.04 y 32.05;

[CVE-2026-9127](https://www.cve.org/CVERecord?id=CVE-2026-9127): versiones 36.00, 35.01, 34.02, 33.02 y 32.05;

[CVE-2026-9128](https://www.cve.org/CVERecord?id=CVE-2026-9128): versiones 36.00, 35.01, 34.03, 33.03 y 32.05.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10714](https://www.cve.org/CVERecord?id=CVE-2026-10714) | Alta | No | Rockwell Automation |
| [CVE-2026-9140](https://www.cve.org/CVERecord?id=CVE-2026-9140) | Alta | No | Rockwell Automation |
| [CVE-2026-10573](https://www.cve.org/CVERecord?id=CVE-2026-10573) | Alta | No | Rockwell Automation |
| [CVE-2026-9127](https://www.cve.org/CVERecord?id=CVE-2026-9127) | Alta | No | Rockwell Automation |
| [CVE-2026-9128](https://www.cve.org/CVERecord?id=CVE-2026-9128) | Alta | No | Rockwell Automation |
| [CVE-2026-9108](https://www.cve.org/CVERecord?id=CVE-2026-9108) | Media | No | Rockwell Automation |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-13).
