---
titulo: "Ausencia de un paso crítico en productos de Moxa"
slug: "ausencia-de-un-paso-critico-en-productos-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-15 00:00:00"
fecha_publicacion_iso: "2026-06-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Servicios almacenamiento", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-9266"]
territorio: "Internacional"
identificador: "INCIBE-2026-423"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ausencia-de-un-paso-critico-en-productos-de-moxa"
---


**INCIBE-CERT publicó el 15 de junio de 2026 el aviso INCIBE-2026-423 de importancia alta (4 sobre 5).**

## Recursos afectados

Serie UC: 1200A: versión 1.4 y anteriores;

2200A: versión 1.4 y anteriores;

3400A: versión 1.2 y anteriores;

4400A: versión 1.3 y anteriores;

8200: versión 1.5 y anteriores.

Serie V:V1200: versión 1.2.0 y anteriores;

V3200: versión 1.1 y anteriores;

V3400: versión 1.1 y anteriores;

V2406C (modelos V2406C WL): versión 1.2 y anteriores.

## Descripción

Moxa ha publicado una vulnerabilidad de severidad alta que, en caso de ser explotada, podría comprometer la información del disco cifrado.

## Solución

Se recomienda a los usuarios que apliquen las últimas actualizaciones de firmware de inmediato para mitigar los riesgos de seguridad asociados.

Los paquetes para solucionar los problemas en los sistemas afectados son:

Serie UC-1200A:MIL3.4.1 y anteriores:linux-image-5.10.0-cip-rt-moxa-am64x = 5.10.234-cip57-rt25-moxa9-1+deb11u6

sparklan-qca9377-driver-5.10.0-cip-rt-moxa-am64x = 5.10.234-cip57-rt25-moxa9-1+deb11u6

MIL4.0.0:linux-image-6.12.0-cip-moxa-am64x = 6.12.39-cip5-moxa13-1+deb13

Serie UC-2200A:MIL3.4.1 y anteriores:linux-image-5.10.0-cip-rt-moxa-am64x = 5.10.234-cip57-rt25-moxa9-1+deb11u6

sparklan-qca9377-driver-5.10.0-cip-rt-moxa-am64x = 5.10.234-cip57-rt25-moxa9-1+deb11u6

MIL4.0.0:linux-image-6.12.0-cip-moxa-am64x = 6.12.39-cip5-moxa13-1+deb13

Serie UC-3400A:MIL3.4.1 y anteriores:linux-image-5.10.0-cip-rt-moxa-am62x = 5.10.234-cip57-rt25-moxa9-1+deb11u6

ublox-m2-maya-w271-driver-5.10.0-cip-rt-moxa = 5.10.234-cip57-rt25-moxa9-1+deb11u6

MIL4.0.0:linux-image-6.12.0-cip-moxa-am62x = 6.12.39-cip5-moxa13-1+deb13

ublox-m2-maya-w271-driver-6.12.0-cip-moxa = 6.12.39-cip5-moxa13-1+deb13

Serie UC-4400A:MIL3.4.1 y anteriores:linux-image-5.10.0-cip-rt-moxa-imx8mp = 5.10.234-cip57-rt25-moxa9-1+deb11u6

emwicon-wmx7205-driver = 5.10.234-cip57-rt25-moxa9-1+deb11u6

MIL4.0.0:linux-image-6.12.0-cip-moxa-imx8mp = 6.12.39-cip5-moxa13-1+deb13

Serie UC-8200:MIL3.4.1 y anteriores:linux-image-5.10.0-cip-rt-moxa-imx7d = 5.10.234-cip57-rt25-moxa9-1+deb11u7

Serie V1200:MIL3:linux-image-5.10.0-cip-rt-moxa-imx8mp = 5.10.234-cip57-rt25-moxa9-1+deb11u6

emwicon-wmx7205-driver = 5.10.234-cip57-rt25-moxa9-1+deb11u6

Serie V3200:MIL3:linux-image-5.10.0-cip-rt-moxa-tigerlake = 5.10.234-cip57-rt25-moxa24-1+deb11

wmx7205-5.10.0-moxa-tigerlake = 5.10.234-cip57-rt25-moxa24-1-tigerlake+deb11

Serie V3400:MIL3:linux-image-5.10.0-cip-rt-moxa-tigerlake = 5.10.234-cip57-rt25-moxa24-1+deb11

wmx7205-5.10.0-moxa-tigerlake = 5.10.234-cip57-rt25-moxa24-1-tigerlake+deb11

El fabricante ofrece un procedimiento para actualizar los sistemas de entornos aislados de la red en su aviso oficial, enlazado en las referencias.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-9266](https://www.cve.org/CVERecord?id=CVE-2026-9266) | Alta | No | Moxa |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/ausencia-de-un-paso-critico-en-productos-de-moxa).
