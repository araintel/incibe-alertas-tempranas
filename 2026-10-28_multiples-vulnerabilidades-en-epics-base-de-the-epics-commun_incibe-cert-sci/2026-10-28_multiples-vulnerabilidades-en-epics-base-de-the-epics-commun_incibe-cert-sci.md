---
titulo: "Múltiples vulnerabilidades en EPICS Base de The EPICS Community"
slug: "multiples-vulnerabilidades-en-epics-base-de-the-epics-community"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-114595", "CVE-2026-114596", "CVE-2026-114597", "CVE-2026-114598"]
territorio: "Internacional"
identificador: "INCIBE-2026-796"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-epics-base-de-epics-community"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-796 de importancia crítica (5 sobre 5).**

## Recursos afectados

EPICS Base, versiones 7.0.10 y anteriores.

## Descripción

Shubham Raj, de Cipher / Causal Security, ha informado a CISA sobre 4 vulnerabilidades en EPICS Base, una crítica y tres altas. Su explotación podría permitir a un atacante remoto sin autenticación corromper memoria, acceder a información sensible, provocar una denegación de servicio o, potencialmente, ejecutar código arbitrario.

## Solución

Actualizar a EPICS Base 7.0.11. Utilizar el archivo base-7.0.11.tar.gz; los archivos automáticos Source code de GitHub omiten submódulos.

Antes del despliegue en producción, comprobar los módulos, las aplicaciones cliente y los IOC, especialmente la compatibilidad con clientes Channel Access antiguos, conforme a las indicaciones del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114595](https://www.cve.org/CVERecord?id=CVE-2026-114595) | Crítica | No | THE EPICS COMMUNITY |
| [CVE-2026-114596](https://www.cve.org/CVERecord?id=CVE-2026-114596) | Alta | No | THE EPICS COMMUNITY |
| [CVE-2026-114597](https://www.cve.org/CVERecord?id=CVE-2026-114597) | Alta | No | THE EPICS COMMUNITY |
| [CVE-2026-114598](https://www.cve.org/CVERecord?id=CVE-2026-114598) | Alta | No | THE EPICS COMMUNITY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-epics-base-de-epics-community).
