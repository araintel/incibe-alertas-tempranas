---
titulo: "Múltiples vulnerabilidades en productos de B&R"
slug: "multiples-vulnerabilidades-en-productos-de-b-r"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-15467"]
territorio: "Internacional"
identificador: "INCIBE-2026-846"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-br-1"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-846 de importancia crítica (5 sobre 5).**

## Recursos afectados

mapp View, versiones anteriores a 6.6.0.

B&R Live Utils, versiones anteriores a 3.0.2.

B&R Linux 12, versiones anteriores a 1.1.1.

PPC80, PPT80 y PFT51, versiones anteriores a 1.8.2.

PPT50, PPC50, PFT50, PPT30 y Terminal OS, versiones anteriores a 1.8.0.

PVI, versiones anteriores a 6.9.0.

ADI OPC UA Server, versiones anteriores a 3.0.0.

## Descripción

B&R ha publicado un aviso sobre 2 vulnerabilidades de OpenSSL, una de severidad crítica y otra media, que afectan a varios de sus productos. El procesamiento de archivos PKCS#12 o mensajes CMS/PKCS#7 manipulados podría interrumpir el servicio o permitir la ejecución de código.

## Solución

Actualizar a las siguientes versiones o posteriores:

mapp View: 6.6.0.

B&R Live Utils: 3.0.2.

B&R Linux 12: 1.1.1.

PPC80, PPT80 y PFT51: 1.8.2.

PPT50, PPC50, PFT50, PPT30 y Terminal OS: 1.8.0.

ADI OPC UA Server: 3.0.0.

La corrección de PVI está prevista para la versión 6.9.0. Mientras esté pendiente, revisar si la instalación procesa archivos PKCS#12 o contenido CMS/PKCS#7 de orígenes no confiables y restringir ese procesamiento. Aislar los equipos afectados mediante cortafuegos y consultar el boletín de B&R.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-15467](https://www.cve.org/CVERecord?id=CVE-2025-15467) | Crítica | No | B&R |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-br-1).
