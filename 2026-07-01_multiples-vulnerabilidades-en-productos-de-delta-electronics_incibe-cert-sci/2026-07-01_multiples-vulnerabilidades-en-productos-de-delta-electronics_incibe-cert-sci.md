---
titulo: "Múltiples vulnerabilidades en productos de Delta Electronics"
slug: "multiples-vulnerabilidades-en-productos-de-delta-electronics"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-01 00:00:00"
fecha_publicacion_iso: "2026-07-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["0day", "Infraestructura crítica", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-12818", "CVE-2026-12819"]
territorio: "Internacional"
identificador: "INCIBE-2026-468"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-delta-1"
---


**INCIBE-CERT publicó el 1 de julio de 2026 el aviso INCIBE-2026-468 de importancia crítica (5 sobre 5).**

## Recursos afectados

Todas las versiones de PLC Delta Electronics DVP12SE.

## Descripción

Adm Bin Harbi (0xnoag) - Corvo Security ha informado sobre 2 vulnerabilidades de severidad crítica que...

## Solución

Delta Electronics es consciente de estas vulnerabilidades y actualmente está trabajando en una solución.

Se recomienda implementar las siguientes medidas de mitigación:

Restringir el acceso al PLC solo a direcciones IP de dispositivos de confianza mediante su función de filtrado IP.

Habilitar autenticación para evitar la descarga o modificación no autorizada de la lógica y parámetros del PLC.

Aislar el PLC en una red OT protegida por firewall, evitando conexión directa a Internet o red corporativa y usando VPN para acceso remoto autorizado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-12818](https://www.cve.org/CVERecord?id=CVE-2026-12818) | critica | no | Delta Electronics |
| [CVE-2026-12819](https://www.cve.org/CVERecord?id=CVE-2026-12819) | critica | no | Delta Electronics |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-delta-1).
