---
titulo: "Múltiples vulnerabilidades en LANTIME Firmware de Meinberg"
slug: "multiples-vulnerabilidades-en-lantime-firmware-de-meinberg"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-22 00:00:00"
fecha_publicacion_iso: "2026-07-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Aviso", "Linux", "OpenSSL", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-32316", "CVE-2026-40164", "CVE-2026-45447", "CVE-2026-49839"]
territorio: "Internacional"
identificador: "INCIBE-2026-504"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-lantime-firmware-de-meinberg-0"
---


**INCIBE-CERT publicó el 22 de julio de 2026 el aviso INCIBE-2026-504 de importancia alta (4 sobre 5).**

## Recursos afectados

LANTIME Firmware, versiones anteriores a la 7.10.013, utilizado en:LANTIME M Series (M100, M150, M200, M250, M300, M320, M400, M450, M600, M900);

LANTIME M Series (M100, M150, M200, M250, M300, M320, M400, M450, M600, M900);

SyncFire Series (SF1000, SF1100, SF1200 y SF1500);

LANTIME CPU Expansions (LCES).

## Descripción

Meinberg ha publicado actualizaciones de seguridad para LANTIME Firmware que corrigen 61 vulnerabilidades, de las cuales 4 son de severidad alta, 31 de severidad media y 26 de severidad baja. La explotación de estas vulnerabilidades podría permitir desde desbordamientos de memoria y uso de memoria tras su liberación (use-after-free) hasta fugas de información, denegaciones de servicio y otros problemas de seguridad dependiendo del componente afectado y de la configuración del sistema.

## Solución

Actualizar LANTIME Firmware a la versión 7.10.013, que incorpora todas las correcciones de seguridad publicadas por Meinberg para los componentes afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-32316](https://www.cve.org/CVERecord?id=CVE-2026-32316) | Alta | No | Meinberg |
| [CVE-2026-40164](https://www.cve.org/CVERecord?id=CVE-2026-40164) | Alta | No | Meinberg |
| [CVE-2026-49839](https://www.cve.org/CVERecord?id=CVE-2026-49839) | Alta | No | Meinberg |
| [CVE-2026-45447](https://www.cve.org/CVERecord?id=CVE-2026-45447) | Alta | No | Meinberg |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-lantime-firmware-de-meinberg-0).
