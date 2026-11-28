---
titulo: "Nivel de cifrado insuficiente en pulseras NFC de CasfID Servicios Tecnológicos"
slug: "nivel-de-cifrado-insuficiente-en-pulseras-nfc-de-casfid-servicios-tecnologicos"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-28 00:00:00"
fecha_publicacion_iso: "2026-07-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Vulnerabilidad"]
cve: ["CVE-2026-4648"]
territorio: "Internacional"
identificador: "INCIBE-2026-513"
importancia: "Media"
importancia_nivel: 3
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/nivel-de-cifrado-insuficiente-en-pulseras-nfc-de-casfid-servicios-tecnologicos"
---


**INCIBE-CERT publicó el 28 de julio de 2026 el aviso INCIBE-2026-513 de importancia media (3 sobre 5).**

## Recursos afectados

Familia de chips MIFARE Classic: variante FM11RF08S.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta al sistema de pago cashless mediante pulseras NFC de CasfID Servicios Tecnológicos. La vulnerabilidad ha sido descubierta por Luis Miranda Acebedo.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y el tipo de vulnerabilidad CWE:

[CVE-2026-4648](https://www.cve.org/CVERecord?id=CVE-2026-4648): CVSS v4.0: 6.8 | CVSS AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N | CWE-326

## Solución

Dado que la vulnerabilidad reside en una debilidad criptográfica a nivel de hardware inherente a la familia MIFARE Classic, se recomienda discontinuar el uso de estos chips (como la variante FM11RF08S) para sistemas de pago y control de acceso crítico. Como solución definitiva, se debe migrar a tecnologías de tarjetas inteligentes que soporten estándares criptográficos robustos y actuales (como AES-128 o superior), tales como la familia MIFARE DESFire (EV2 o EV3).

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-4648](https://www.cve.org/CVERecord?id=CVE-2026-4648) | Media | No | MIFARE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/nivel-de-cifrado-insuficiente-en-pulseras-nfc-de-casfid-servicios-tecnologicos).
