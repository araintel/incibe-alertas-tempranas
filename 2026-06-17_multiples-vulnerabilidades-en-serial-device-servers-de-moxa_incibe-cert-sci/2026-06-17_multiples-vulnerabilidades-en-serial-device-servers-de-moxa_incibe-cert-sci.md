---
titulo: "Múltiples vulnerabilidades en Serial Device Servers de Moxa"
slug: "multiples-vulnerabilidades-en-serial-device-servers-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-17 00:00:00"
fecha_publicacion_iso: "2026-06-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Aviso", "Confidencialidad", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Disponibilidad", "Explotación de Vulnerabilidades de software", "Integridad", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-10825", "CVE-2026-10828", "CVE-2026-10829", "CVE-2026-10831"]
territorio: "Internacional"
identificador: "INCIBE-2026-432"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-serial-device-servers-de-moxa"
---


**INCIBE-CERT publicó el 17 de junio de 2026 el aviso INCIBE-2026-432 de importancia alta (4 sobre 5).**

## Recursos afectados

Serial Device Servers de Moxa:

NPort 6000 Series;

NPort 6100/6200 Series;

NPort 6400/6600 Series;

CN2600 Series;

NPort 6000-G2 Series;

NPort 6100-G2/6200-G2 Series;

NPort 6400-G2 Series;

NPort 6600-G2 Series;

NPort W2150A/W2250A Series;

NPort W2150A-W4/W2250-W4 Series.

Versiones afectadas:

Firmware v2.3 y anteriores;

Firmware v4.6 y anteriores;

Firmware v1.1.0 y anteriores;

Firmware v1.5 y anteriores;

## Descripción

Artur Witek y Remi ONNO junto a Moxa han publicado 4 vulnerabilidades: 2 de severidad alta y 2 medias que, en caso de ser explotadas, podrían permitir a un atacante provocar una denegación de servicio (DoS), acceder a información sensible, ejecutar código arbitrario con privilegios elevados o alterar el funcionamiento de los dispositivos afectados.

## Solución

El fabricante recomienda actualizar los dispositivos afectados a las versiones de firmware corregidas:

NPort 6000-G2 / 6100-G2 / 6200-G2 / 6400-G2 / 6600-G2: actualizar a firmware v1.2.0 o posterior.

NPort W2150A-W4-W2250A-W4: actualizar a firmware v1.5.1 o posterior.

CN2600: aplicar el parche de seguridad v4.6.11.

NPort 6000 / 6100 / 6200 / 6400 / 6600: aplicar el parche de seguridad v2.3.9.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10825](https://www.cve.org/CVERecord?id=CVE-2026-10825) | Alta | No | Moxa |
| [CVE-2026-10829](https://www.cve.org/CVERecord?id=CVE-2026-10829) | Alta | No | Moxa |
| [CVE-2026-10831](https://www.cve.org/CVERecord?id=CVE-2026-10831) | Media | No | Moxa |
| [CVE-2026-10828](https://www.cve.org/CVERecord?id=CVE-2026-10828) | Media | No | Moxa |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-serial-device-servers-de-moxa).
