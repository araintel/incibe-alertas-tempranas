---
titulo: "Uso de memoria liberada en productos de WAGO"
slug: "uso-de-memoria-liberada-en-productos-de-wago"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Linux", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-988"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-productos-de-wago"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-988 de importancia crítica (5 sobre 5).**

## Recursos afectados

Equipos con wago_os_linux y firmware anterior a 4.10.4 (FW32). Los signos de interrogación representan las variantes de las referencias del fabricante.

CC100 (0751-9?0?).

Edge Controller (0752-8303-8000-0002).

PFC100 G2 (0750-811?-????-????) y PFC200 G2 (0750-821?-????-????).

PFC300 (0750-8302).

TP600 (0762-420?-8000-000?, 0762-430?-8000-000?, 0762-520?-8000-000?, 0762-530?-8000-000?, 0762-620?-8000-000? y 0762-630?-8000-000?).

WP400 (0762-340?).

## Descripción

WAGO, en coordinación con CERT@VDE, ha publicado 1 vulnerabilidad de severidad crítica en la gestión de conexiones TCP sobre IPv4 del núcleo de Linux. Un atacante remoto sin autenticar podría provocar la caída del núcleo e interrumpir el servicio del dispositivo industrial.

## Solución

Actualizar todos los modelos afectados a la versión de firmware 4.10.4 (FW32) o posterior, según el documento CSAF de VDE-2026-179.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | WAGO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-productos-de-wago).
