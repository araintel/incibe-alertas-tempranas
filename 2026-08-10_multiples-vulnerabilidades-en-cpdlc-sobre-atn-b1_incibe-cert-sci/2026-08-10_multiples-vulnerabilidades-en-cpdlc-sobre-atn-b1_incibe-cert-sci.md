---
titulo: "Múltiples vulnerabilidades en CPDLC sobre ATN-B1"
slug: "multiples-vulnerabilidades-en-cpdlc-sobre-atn-b1"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-10 00:00:00"
fecha_publicacion_iso: "2026-08-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Aéreo", "Cifrado", "Comunicaciones y redes", "Sistema vulnerable", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-71409", "CVE-2025-71410", "CVE-2025-71411", "CVE-2025-71412", "CVE-2025-71413"]
territorio: "Internacional"
identificador: "INCIBE-2026-540"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-cpdlc-sobre-atn-b1"
---


**INCIBE-CERT publicó el 10 de agosto de 2026 el aviso INCIBE-2026-540 de importancia alta (4 sobre 5).**

## Recursos afectados

CPDLC sobre ATN-B1 (90-117 Data Link Communications)

## Descripción

El protocolo CPDLC se basa en enlaces de radiofrecuencia heredados que transmiten mensajes en texto plano sin autenticación. Las investigaciones demuestran que estas características permiten la inyección no autorizada de mensajes, condiciones de denegación de servicio y reinicios forzados de sesión. Estas vulnerabilidades no suponen una condición insegura para la aeronave, pero pueden degradar los márgenes de seguridad operacional al aumentar la carga de trabajo o retrasar las instrucciones críticas para la seguridad.

## Solución

Actualmente, no hay ninguna solución disponible. Estas vulnerabilidades en la pila de protocolos CPDLC pueden explotarse en un entorno de laboratorio. Sin embargo, requieren que se cumplan condiciones muy específicas y es improbable que se exploten fuera de un entorno de laboratorio. En el caso de detectar actividades maliciosas sospechosas deben notificarse a las autoridades aeronáuticas competentes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-71409](https://www.cve.org/CVERecord?id=CVE-2025-71409) | Alta | No | CPDLC |
| [CVE-2025-71412](https://www.cve.org/CVERecord?id=CVE-2025-71412) | Alta | No | CPDLC |
| [CVE-2025-71410](https://www.cve.org/CVERecord?id=CVE-2025-71410) | Media | No | CPDLC |
| [CVE-2025-71411](https://www.cve.org/CVERecord?id=CVE-2025-71411) | Media | No | CPDLC |
| [CVE-2025-71413](https://www.cve.org/CVERecord?id=CVE-2025-71413) | Media | No | CPDLC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-cpdlc-sobre-atn-b1).
