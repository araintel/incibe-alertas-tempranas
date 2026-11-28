---
titulo: "Múltiples vulnerabilidades en ASE2000 V2 de Applied Systems Engineering"
slug: "multiples-vulnerabilidades-en-ase2000-v2-de-applied-systems-engineering"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-28 00:00:00"
fecha_publicacion_iso: "2026-08-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Industria química", "Infraestructura crítica", "Sector aguas", "Sector energía"]
cve: ["CVE-2018-1285", "CVE-2026-18717"]
territorio: "Internacional"
identificador: "INCIBE-2026-589"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-ase2000-v2-de-applied-systems-engineering"
---


**INCIBE-CERT publicó el 28 de agosto de 2026 el aviso INCIBE-2026-589 de importancia crítica (5 sobre 5).**

## Recursos afectados

ASE2000, versiones desde la 2.25 hasta la 2.37.

## Descripción

Enoch Wang ha reportado 2 vulnerabilidades críticas que podrían permitir a un atacante leer o escribir archivos locales arbitrarios, provocar que la aplicación emita solicitudes de red salientes o interceptar la conexión para suplantar la identidad del interlocutor de confianza, completar el protocolo de enlace TLS y leer o modificar las comunicaciones protegidas.

## Solución

ASE/Kalkitech ofrece una versión mejorada, la 2.38, que corrige ambas vulnerabilidades.

En la versión 2.38, la biblioteca log4net incluida, se actualiza a la versión 3.3.1.0 y se corrige la lógica de validación del certificado de cliente TLS IEC 60870-5-104 para garantizar una validación adecuada de las condiciones de error del certificado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-18717](https://www.cve.org/CVERecord?id=CVE-2026-18717) | Crítica | No | Applied Systems Engineering |
| [CVE-2018-1285](https://www.cve.org/CVERecord?id=CVE-2018-1285) | Crítica | No | Applied Systems Engineering |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-ase2000-v2-de-applied-systems-engineering).
