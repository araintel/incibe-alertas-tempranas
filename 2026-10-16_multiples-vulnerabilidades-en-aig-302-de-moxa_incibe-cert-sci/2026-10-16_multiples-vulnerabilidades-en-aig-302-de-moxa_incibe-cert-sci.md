---
titulo: "Múltiples vulnerabilidades en AIG-302 de Moxa"
slug: "multiples-vulnerabilidades-en-aig-302-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-16 00:00:00"
fecha_publicacion_iso: "2026-10-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Cifrado", "Divulgación de información", "IoT", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109813"]
territorio: "Internacional"
identificador: "INCIBE-2026-748"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-aig-302-de-moxa"
---


**INCIBE-CERT publicó el 16 de octubre de 2026 el aviso INCIBE-2026-748 de importancia alta (4 sobre 5).**

## Recursos afectados

Moxa AIG-302 Series, versiones de firmware 1.4.0 y anteriores.

## Descripción

Ievgen Bondarenko ha informado sobre 2 vulnerabilidades: una de severidad alta y una de severidad media que, en caso de ser explotadas, podrían permitir el acceso a información confidencial, incluido material criptográfico, o comprometer la confidencialidad e integridad de las comunicaciones.

## Solución

Actualizar el firmware de AIG-302 Series a la versión 1.4.1.

La actualización puede obtenerse desde la consola web del dispositivo, accediendo a Maintenance > Software Upgrades y seleccionando Check for upgrades. También puede descargarse desde la web oficial del producto o desde el servicio Moxa Software Release Service.

Si no es posible aplicar la actualización, se recomienda implementar las medidas generales de seguridad proporcionadas por Moxa.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109813](https://www.cve.org/CVERecord?id=CVE-2026-109813) | Alta | No | MOXA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-aig-302-de-moxa).
