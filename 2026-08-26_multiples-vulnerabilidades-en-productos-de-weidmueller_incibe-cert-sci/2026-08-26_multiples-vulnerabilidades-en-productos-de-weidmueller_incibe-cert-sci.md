---
titulo: "Múltiples vulnerabilidades en productos de Weidmueller"
slug: "multiples-vulnerabilidades-en-productos-de-weidmueller"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-26 00:00:00"
fecha_publicacion_iso: "2026-08-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Aviso", "Configuración", "Disponibilidad", "Fuga de información", "Inyección", "Sistemas de control industrial", "SMS", "Vulnerabilidad"]
cve: ["CVE-2026-63586", "CVE-2026-63587"]
territorio: "Internacional"
identificador: "INCIBE-2026-583"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-weidmueller"
---


**INCIBE-CERT publicó el 26 de agosto de 2026 el aviso INCIBE-2026-583 de importancia crítica (5 sobre 5).**

## Recursos afectados

IE-SR-2TX-WL: versiones del firmware IE-SR-2TX-WL posteriores a la 1.52 incluida hasta la V1.57;

IE-SR-2TX-WL-4G-EU: versiones del firmware IE-SR-2TX-WL-4G posteriores a la 1.67 incluida hasta la V1.74;

IE-SR-2TX-WL-4G-US-V: versiones del firmware IE-SR-2TX-WL-4G posteriores a la 1.67 incluida hasta la V1.74.

## Descripción

Weidmueller ha publicado 2 vulnerabilidades: 1 de severidad crítica y 1 de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante realizar una inyección de comandos del sistema operativo, una manipulación limitada de la configuración, provocar una fuga de información limitada o, potencialmente, la pérdida total de disponibilidad.

## Solución

Weidmueller recomienda encarecidamente a los usuarios afectados que restrinjan el acceso a la interfaz de administración web mediante reglas de firewall, listas de control de acceso (ACL), una VPN o una red de administración de confianza, y se aseguren de que la interfaz no esté expuesta directamente a internet. Además recomienda que desactiven la función "Enable reception of SMS control messages" en los dispositivos IE-SR-2TX-WL-4G para evitar la ejecución de comandos SMS no autorizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-63586](https://www.cve.org/CVERecord?id=CVE-2026-63586) | Crítica | No | WEIDMUELLER |
| [CVE-2026-63587](https://www.cve.org/CVERecord?id=CVE-2026-63587) | Alta | No | WEIDMUELLER |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-weidmueller).
