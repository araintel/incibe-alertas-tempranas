---
titulo: "Denegación de servicio en productos de la serie MELSEC iQ-F de Mitsubishi Electric"
slug: "denegacion-de-servicio-en-productos-de-la-serie-melsec-iq-f-de-mitsubishi-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-18 00:00:00"
fecha_publicacion_iso: "2026-06-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-8805", "CVE-2026-8806"]
territorio: "Internacional"
identificador: "INCIBE-2026-438"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/denegacion-de-servicio-en-productos-de-la-serie-melsec-iq-f-de-mitsubishi"
---


**INCIBE-CERT publicó el 18 de junio de 2026 el aviso INCIBE-2026-438 de importancia alta (4 sobre 5).**

## Recursos afectados

Los siguientes productos de la serie MELSEC iQ-F:

FX5-EIP EtherNet/IP Module FX5-EIP, versión 1.000 y anteriores;

FX5-ENET/IP Ethernet Module FX5-ENET/IP, todas las versiones.

## Descripción

Mitsubishi ha publicado 2 avisos de seguridad donde informan, en cada uno de ellos, de 1 vulnerabilidad de severidad alta que, en caso de ser explotada, podría provocar una denegación de servicio en el dispositivo.

## Solución

Para el producto FX5-EIP EtherNet/IP Module FX5-EIP, actualizarlo a la versión 1.001 o posterior.

Para el producto FX5-ENET/IP Ethernet Module FX5-ENET/IP el fabricante no va a lanzar una nueva versión. Como soluciones alternativas se propone:

Opción A) Migrar a FX5-EIP EtherNet/IP Module FX5-EIP

Opción B) Aplicar las siguientes medidas de mitigación para reducir el riesgo de verse afectados por esta vulnerabilidad:Utilice un cortafuegos, red privada virtual (VPN), etc., para prevenir el acceso no autorizado cuando sea necesario acceder a Internet.

Utilice este dispositivo desde una LAN y bloquee el acceso desde redes y host que no sean de confianza.

Utilice la función de filtrado de IP en el producto afectado para bloquear el acceso de host no confiables.

Restrinja el acceso físico al producto afectado y a los PCs y dispositivos de red a los que está conectado.

Instale un antimalware en los PCs que accedan al producto afectado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-8805](https://www.cve.org/CVERecord?id=CVE-2026-8805) | Alta | No | Mitsubishi Electric |
| [CVE-2026-8806](https://www.cve.org/CVERecord?id=CVE-2026-8806) | Alta | No | Mitsubishi Electric |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/denegacion-de-servicio-en-productos-de-la-serie-melsec-iq-f-de-mitsubishi).
