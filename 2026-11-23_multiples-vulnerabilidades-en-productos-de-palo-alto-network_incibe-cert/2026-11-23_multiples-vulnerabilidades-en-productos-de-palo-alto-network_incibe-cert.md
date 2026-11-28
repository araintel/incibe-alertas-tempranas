---
titulo: "Múltiples vulnerabilidades en productos de Palo Alto Networks"
slug: "multiples-vulnerabilidades-en-productos-de-palo-alto-networks"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-23 00:00:00"
fecha_publicacion_iso: "2026-11-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Cortafuego", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-123007", "CVE-2026-123633"]
territorio: "Internacional"
identificador: "INCIBE-2026-934"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-palo-alto-networks"
---


**INCIBE-CERT publicó el 23 de noviembre de 2026 el aviso INCIBE-2026-934 de importancia crítica (5 sobre 5).**

## Recursos afectados

PAN-OS y Panorama, tanto virtual como en equipos M-Series, cuando tienen habilitada la opción HTTP/2 en una versión afectada:

PAN-OS 12.2, versiones anteriores a 12.2.4-h3.

PAN-OS 12.1, desde 12.1.5 hasta la corrección correspondiente a su línea de mantenimiento.

PAN-OS 11.2, desde 11.2.8 hasta la corrección correspondiente a su línea de mantenimiento.

## Descripción

Xint.io, junto con otros investigadores, ha informado sobre 2 vulnerabilidades de severidad crítica en el componente NGINX que utilizan PAN-OS y Panorama. Si HTTP/2 está habilitado, un atacante remoto sin autenticar podría interrumpir el servicio y, en determinadas condiciones, ejecutar código con los permisos del proceso afectado. Palo Alto Networks indica que no tiene constancia de explotación maliciosa.

## Solución

Rama 12.2: actualizar a 12.2.4-h3 o posterior.

Rama 12.1: actualizar a 12.1.10-h6 o posterior. Para instalaciones entre 12.1.5 y 12.1.7, el fabricante también indica 12.1.7-h15.

Rama 11.2: actualizar a 11.2.16-h3 o posterior. Para instalaciones entre 11.2.8 y 11.2.10, el fabricante también indica 11.2.10-h19. Para las comprendidas entre 11.2.11 y 11.2.13, indica 11.2.13-h6.

El boletín mantiene el 23/11/2026 como fecha estimada para 12.1.7-h15, 11.2.10-h19 y 11.2.13-h6. Comprobar su disponibilidad en el portal de soporte antes de planificar el cambio. Como medida temporal, deshabilitar la opción HTTP/2 en PAN-OS y Panorama. Palo Alto Networks gestiona directamente las correcciones de sus servicios en la nube.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) | Crítica | No | PALO ALTO NETWORKS |
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | PALO ALTO NETWORKS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-palo-alto-networks).
