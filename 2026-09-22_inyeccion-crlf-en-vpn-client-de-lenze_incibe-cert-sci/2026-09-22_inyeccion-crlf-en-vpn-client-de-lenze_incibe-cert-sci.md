---
titulo: "Inyección CRLF en VPN Client de Lenze"
slug: "inyeccion-crlf-en-vpn-client-de-lenze"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-22 00:00:00"
fecha_publicacion_iso: "2026-09-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Inyección", "IoT", "RCE", "Sistemas de control industrial", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-75925"]
territorio: "Internacional"
identificador: "INCIBE-2026-653"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-crlf-en-vpn-client-de-lenze"
---


**INCIBE-CERT publicó el 22 de septiembre de 2026 el aviso INCIBE-2026-653 de importancia crítica (5 sobre 5).**

## Recursos afectados

Lenze VPN Client, versiones 1.0.0 y posteriores, pero anteriores a la 1.4.7, utilizado en combinación con el gateway IoT x500.

## Descripción

CERT@VDE en coordinación con Lenze ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante ejecutar comandos con privilegios de root o SYSTEM y comprometer por completo el equipo en el que se encuentra instalado el cliente VPN.

## Solución

Actualizar Lenze VPN Client a la versión 1.4.7 o posterior en todos los equipos en los que se encuentre instalado.

El entorno en la nube de Lenze bloquea las conexiones realizadas desde versiones anteriores. Cuando se intenta establecer una conexión utilizando un cliente vulnerable, se muestra un mensaje indicando que es necesaria una versión más reciente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-75925](https://www.cve.org/CVERecord?id=CVE-2026-75925) | Crítica | No | LENZE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-crlf-en-vpn-client-de-lenze).
