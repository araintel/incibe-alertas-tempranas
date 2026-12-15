---
titulo: "Desbordamiento de búfer en productos de HPE"
slug: "desbordamiento-de-bufer-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-14 00:00:00"
fecha_publicacion_iso: "2026-12-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Desbordamiento", "Hardware", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-97631"]
territorio: "Internacional"
identificador: "INCIBE-2026-1020"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-hpe-0"
---


**INCIBE-CERT publicó el 14 de diciembre de 2026 el aviso INCIBE-2026-1020 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Superdome Flex 280 Server, versiones anteriores a v2.18.01.

HPE Superdome Flex Server, versiones anteriores a v4.18.01.

HPE Compute Scale-up Server 3200, versiones anteriores a v1.78.24.

HPE Compute Scale-up Server 3250, versiones anteriores a v1.04.36.

## Descripción

Alex Matrosov y Dan Holmes-Mitra han informado sobre 1 vulnerabilidad de severidad crítica en el componente TianoCore EDK II PXE de los servidores HPE Superdome Flex, Superdome Flex 280 y Compute Scale-up Server 3200 y 3250. Su explotación podría permitir a un atacante sin autenticar ejecutar código antes de que se cargue el sistema operativo.

## Solución

Actualizar el firmware de BIOS con el paquete correspondiente o posterior:

HPE Superdome Flex 280 Server: v2.18.01.

HPE Superdome Flex Server: v4.18.01.

HPE Compute Scale-up Server 3200: v1.78.24.

HPE Compute Scale-up Server 3250: v1.04.36.

Obtener el paquete en el centro de soporte de HPE, buscando el producto y accediendo a la pestaña Downloads. Revisar Revision History para comprobar si existe una versión posterior, conforme al boletín HPESBHF05200 rev.2.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-97631](https://www.cve.org/CVERecord?id=CVE-2026-97631) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-hpe-0).
