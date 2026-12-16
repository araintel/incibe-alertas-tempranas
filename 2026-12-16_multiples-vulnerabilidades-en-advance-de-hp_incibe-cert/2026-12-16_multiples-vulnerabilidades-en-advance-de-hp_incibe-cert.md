---
titulo: "Múltiples vulnerabilidades en Advance de HP"
slug: "multiples-vulnerabilidades-en-advance-de-hp"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Escalada de privilegios", "HP", "Path Traversal", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-136463", "CVE-2026-136464", "CVE-2026-136465", "CVE-2026-136466", "CVE-2026-136467", "CVE-2026-136468", "CVE-2026-136469", "CVE-2026-136470"]
territorio: "Internacional"
identificador: "INCIBE-2026-1034"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-advance-de-hp"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1034 de importancia crítica (5 sobre 5).**

## Recursos afectados

HP Advance AC Prints & Scan, versiones anteriores a V1R4.0.28.

HP Advance Output Central, versiones anteriores a V1R4.0.31.

HP Advance Gateway, versiones anteriores a V1R4.0.28.

## Descripción

Joseph Chiarchiaro, investigador independiente, ha informado sobre 17 vulnerabilidades en HP Advance, 8 de severidad crítica, 8 altas y 1 media. Su explotación podría permitir a un atacante elevar privilegios, interrumpir el servicio, acceder a información confidencial o ejecutar código de forma remota en el servidor que aloja el software.

## Solución

Comprobar qué componentes de HP Advance están instalados en cada servidor y solicitar los paquetes de actualización al equipo de soporte de HP a través de e-sw-ops-support@hp.com, según indica el boletín HPSBPI04175.

HP Advance AC Prints & Scan, instalar V1R4.0.28 o posterior.

HP Advance Output Central, instalar V1R4.0.31 o posterior.

HP Advance Gateway, instalar V1R4.0.28 o posterior.

Comprobar por separado la versión de cada componente tras la instalación y realizar una prueba de impresión y digitalización en los servicios actualizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-136463](https://www.cve.org/CVERecord?id=CVE-2026-136463) | Crítica | No | HP |
| [CVE-2026-136464](https://www.cve.org/CVERecord?id=CVE-2026-136464) | Crítica | No | HP |
| [CVE-2026-136465](https://www.cve.org/CVERecord?id=CVE-2026-136465) | Crítica | No | HP |
| [CVE-2026-136466](https://www.cve.org/CVERecord?id=CVE-2026-136466) | Crítica | No | HP |
| [CVE-2026-136467](https://www.cve.org/CVERecord?id=CVE-2026-136467) | Crítica | No | HP |
| [CVE-2026-136468](https://www.cve.org/CVERecord?id=CVE-2026-136468) | Crítica | No | HP |
| [CVE-2026-136469](https://www.cve.org/CVERecord?id=CVE-2026-136469) | Crítica | No | HP |
| [CVE-2026-136470](https://www.cve.org/CVERecord?id=CVE-2026-136470) | Crítica | No | HP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-advance-de-hp).
