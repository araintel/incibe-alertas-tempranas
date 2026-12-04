---
titulo: "Desbordamiento de búfer en productos de B&R"
slug: "desbordamiento-de-bufer-en-productos-de-b-r"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-04 00:00:00"
fecha_publicacion_iso: "2026-12-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Navegador", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-982"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-productos-de-br"
---


**INCIBE-CERT publicó el 4 de diciembre de 2026 el aviso INCIBE-2026-982 de importancia crítica (5 sobre 5).**

## Recursos afectados

mapp View: versiones anteriores a 6.8.2 (solo el componente de ingeniería de B&R Automation Studio; las aplicaciones compiladas no están afectadas).

APROL: todas las versiones.

PPC80, PPT50, PPC50, PPT80, PFT51, PFT50, PPT30 y Terminal OS: todas las versiones, únicamente el navegador Chromium.

## Descripción

B&R ha publicado 1 vulnerabilidad de severidad crítica en varios de sus productos, cuya explotación podría provocar la divulgación de información sensible, una denegación de servicio o la ejecución de código arbitrario.

## Solución

Actualizar mapp View a la versión 6.8.2 siguiendo el manual del producto. No es necesario actualizar las aplicaciones compiladas.

Para el resto de productos, el fabricante tiene pendiente publicar correcciones. Mientras tanto, recomienda:

En los equipos con Chromium afectado, acceder únicamente a sitios y recursos de confianza mediante HTTPS con certificados válidos, sin ignorar sus advertencias.

Segmentar las redes industriales, restringir el acceso físico y lógico, minimizar la exposición a Internet y mantener los sistemas actualizados.

Estas medidas reducen la exposición, pero no eliminan la vulnerabilidad. Consultar las próximas revisiones del boletín del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | B&R |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-productos-de-br).
