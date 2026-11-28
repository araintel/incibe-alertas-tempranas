---
titulo: "Múltiples vulnerabilidades en PowerSYSTEM Center de Subnet Solutions"
slug: "multiples-vulnerabilidades-en-powersystem-center-de-subnet-solutions"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-04 00:00:00"
fecha_publicacion_iso: "2026-11-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Sector energía", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-63017", "CVE-2026-63774"]
territorio: "Internacional"
identificador: "INCIBE-2026-829"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-powersystem-center-de-subnet-2"
---


**INCIBE-CERT publicó el 4 de noviembre de 2026 el aviso INCIBE-2026-829 de importancia crítica (5 sobre 5).**

## Recursos afectados

PowerSYSTEM Center 2020, versiones 5.29.x y anteriores ([CVE-2026-63017](https://www.cve.org/CVERecord?id=CVE-2026-63017)).

PowerSYSTEM Center 2024, versiones 6.0.x a 6.2.x: ambas vulnerabilidades.

PowerSYSTEM Center 2026, versiones 7.0.x a 7.1.x: ambas vulnerabilidades.

## Descripción

Chinmay Patel, de Digital Boundary Group, ha informado sobre 2 vulnerabilidades de severidad crítica en PowerSYSTEM Center que podrían permitir a un usuario autenticado acceder a recursos restringidos o ejecutar consultas SQL no autorizadas.

## Solución

PowerSYSTEM Center 2020: instalar Update 30.

PowerSYSTEM Center 2024 y 2026: actualizar a PowerSYSTEM Center 2026 Update 1.1.

Si no es posible actualizar, supervisar la actividad de los usuarios y deshabilitar su acceso al diseñador de informes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-63017](https://www.cve.org/CVERecord?id=CVE-2026-63017) | Crítica | No | SUBNET SOLUTIONS |
| [CVE-2026-63774](https://www.cve.org/CVERecord?id=CVE-2026-63774) | Crítica | No | SUBNET SOLUTIONS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-powersystem-center-de-subnet-2).
