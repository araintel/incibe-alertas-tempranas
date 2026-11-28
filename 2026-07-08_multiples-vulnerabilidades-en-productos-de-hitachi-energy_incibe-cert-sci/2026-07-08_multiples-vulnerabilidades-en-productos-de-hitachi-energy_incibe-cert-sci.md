---
titulo: "Múltiples vulnerabilidades en productos de Hitachi Energy"
slug: "multiples-vulnerabilidades-en-productos-de-hitachi-energy"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-08 00:00:00"
fecha_publicacion_iso: "2026-07-08T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "RCE", "Sector energía", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-10763", "CVE-2026-42945"]
territorio: "Internacional"
identificador: "INCIBE-2026-475"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hitachi-energy-1"
---


**INCIBE-CERT publicó el 8 de julio de 2026 el aviso INCIBE-2026-475 de importancia alta (4 sobre 5).**

## Recursos afectados

PROMOD V versiones 1.0.10 y anteriores;

e-mesh EMS versiones 4.1.6, 4.4.2 y 4.7.0.

## Descripción

El equipo internacional de Hitachi Energy ha informado sobre dos vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían provocar una denegación de servicio, ejecución de código remoto y robo de credenciales, secuestro de sesión o acceso no autorizado.

## Solución

PROMOD V: actualizar a la versión 1.0.11 y habilitar HTTPS en el servidor Digipede;

e-mesh EMS: actualizar NGINX a la versión 1.30.2 o la más reciente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10763](https://www.cve.org/CVERecord?id=CVE-2026-10763) | Alta | No | Hitachi Energy |
| [CVE-2026-42945](https://www.cve.org/CVERecord?id=CVE-2026-42945) | Alta | No | Hitachi Energy |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hitachi-energy-1).
