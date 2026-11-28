---
titulo: "Múltiples vulnerabilidades en IndustrialPI de Pilz"
slug: "multiples-vulnerabilidades-en-industrialpi-de-pilz"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-05 00:00:00"
fecha_publicacion_iso: "2026-08-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Sistema operativo", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-31431", "CVE-2026-43284", "CVE-2026-46300"]
territorio: "Internacional"
identificador: "INCIBE-2026-533"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-industrialpi-de-pilz"
---


**INCIBE-CERT publicó el 5 de agosto de 2026 el aviso INCIBE-2026-533 de importancia alta (4 sobre 5).**

## Recursos afectados

IndustrialPI OS 10.06.2025 instalado en IndustrialPI 4 versión: linux-image-revpi-v8;

IndustrialPI OS 23.06.2025 instalado en IndustrialPI 4 versión: linux-image-revpi-v8;

IndustrialPI OS 25.12.2025 instalado en IndustrialPI 4 versión: linux-image-revpi-v8.

## Descripción

CERT@VDE, en coordinación con Pilz, ha publicado varias vulnerabilidades en el kernel de Linux utilizado en IndustrialPI, cuya explotación podría permitir a un atacante tomar el control del dispositivo.

## Solución

Se recomienda actualizar el paquete del kernel linux-image-revpi-v8 a la versión 6.12.91-revpi0-rpi-v8 o superior. Puede descargarse desde el sitio web de Pilz para instalar la nueva versión del firmware "IndustrialPI OS 15.06.2026".

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-43284](https://www.cve.org/CVERecord?id=CVE-2026-43284) | Alta | No | Pilz |
| [CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300) | Alta | No | Pilz |
| [CVE-2026-31431](https://www.cve.org/CVERecord?id=CVE-2026-31431) | Alta | No | Pilz |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-industrialpi-de-pilz).
