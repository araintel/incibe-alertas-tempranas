---
titulo: "[Actualización 09/11/2026] Múltiples vulnerabilidades en productos de Schneider Electric"
slug: "actualizacion-09-11-2026-multiples-vulnerabilidades-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-09 00:00:00"
fecha_publicacion_iso: "2026-11-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "PHP", "Schneider Electric", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-804"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-14"
---


**INCIBE-CERT publicó el 9 de noviembre de 2026 el aviso INCIBE-2026-804 de importancia crítica (5 sobre 5).**

## Recursos afectados

EcoStruxure Control Engineering: todas las versiones.

EcoStruxure Foxboro DCS H90 Server: HPE ProLiant DL380 GEN9 con Windows Server OS 2016.

EcoStruxure Security Expert Web Client: versiones anteriores a 1.48.4.0.

ProLeiT LINEoptimize, anteriormente Plant iT LMS: todas las versiones.

## Solución

Control Engineering: la máquina virtual se actualiza automáticamente si tiene acceso a debian.org y sury.org. Sin acceso, solicitar el parche a esxcontrolengineering.support@se.com.

Foxboro DCS H90 Server: bloquear los puertos TCP 2301 y 2381, utilizados por HPE System Management Homepage.

Security Expert Web Client: actualizar a 1.48.4.0 mediante el servicio de atención al cliente.

LINEoptimize: solicitar la corrección a helpdesk@proleit.com.

Aislar los sistemas de Internet mediante cortafuegos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | SCHNEIDER ELECTRIC |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-14).
