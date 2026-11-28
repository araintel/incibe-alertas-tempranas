---
titulo: "Múltiples vulnerabilidades en productos de WAGO"
slug: "multiples-vulnerabilidades-en-productos-de-wago"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-03 00:00:00"
fecha_publicacion_iso: "2026-11-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-816"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wago-3"
---


**INCIBE-CERT publicó el 3 de noviembre de 2026 el aviso INCIBE-2026-816 de importancia crítica (5 sobre 5).**

## Recursos afectados

Dispositivos con wago_os_linux anterior a 4.10.4 (FW32), servidor web integrado habilitado y una versión vulnerable de PHP:

CC100: 0751-9?0?.

Edge Controller: 0752-8303-8000-0002.

PFC100 G2: 0750-811?-????-????.

PFC200 G2: 0750-821?-???-???.

PFC300: 0750-8302.

TP600: 0762-420?-8000-000?, 0762-430?-8000-000?, 0762-520?-8000-000?, 0762-530?-8000-000?, 0762-620?-8000-000? y 0762-630?-8000-000?.

WP400: 0762-340?.

## Descripción

WAGO ha publicado un aviso sobre 2 vulnerabilidades de severidad crítica de PHP que podrían permitir ejecutar código remoto en el proceso del servidor web de los dispositivos afectados.

## Solución

En equipos con 4.9.1 (FW31), instalar el parche de seguridad IPK correspondiente del centro de descargas de WAGO. El fabricante señala 4.10.4 (FW32) como versión corregida y prescribe el parche IPK mientras FW32 no esté disponible.

Como mitigación, deshabilitar el servidor web del dispositivo desde los ajustes de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | WAGO |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | WAGO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-wago-3).
