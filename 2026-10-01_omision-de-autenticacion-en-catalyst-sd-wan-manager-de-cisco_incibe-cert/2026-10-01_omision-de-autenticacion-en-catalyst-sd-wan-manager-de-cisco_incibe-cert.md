---
titulo: "Omisión de autenticación en Catalyst SD-WAN Manager de Cisco"
slug: "omision-de-autenticacion-en-catalyst-sd-wan-manager-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-01 00:00:00"
fecha_publicacion_iso: "2026-10-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Cisco", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-76504"]
territorio: "Internacional"
identificador: "INCIBE-2026-685"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-catalyst-sd-wan-manager-de-cisco"
---


**INCIBE-CERT publicó el 1 de octubre de 2026 el aviso INCIBE-2026-685 de importancia crítica (5 sobre 5).**

## Recursos afectados

Cisco Catalyst SD-WAN Manager, independientemente de su configuración, en las siguientes versiones:

anteriores a la 20.9;

20.9, anteriores a la 20.9.10.1;

20.12, anteriores a la 20.12.8.2;

20.15, anteriores a la 20.15.6.1;

20.18, anteriores a la 20.18.4.1;

26.1, anteriores a la 26.1.2.1;

26.2, anteriores a la 26.2.1.

## Descripción

Cisco ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto no autenticado eludir la autenticación y acceder a la API de Cisco Catalyst SD-WAN Manager con privilegios de administrador.

Cisco ha confirmado la explotación activa de [CVE-2026-76504](https://www.cve.org/CVERecord?id=CVE-2026-76504).

## Solución

Actualizar Cisco Catalyst SD-WAN Manager a las siguientes versiones:

versiones anteriores a la 20.9: migrar a una versión corregida;

20.9: actualizar a la versión 20.9.10.1;

20.12: actualizar a la versión 20.12.8.2;

20.15: actualizar a la versión 20.15.6.1;

20.18: actualizar a la versión 20.18.4.1;

26.1: actualizar a la versión 26.1.2.1;

26.2: actualizar a la versión 26.2.1.

Cisco también ha corregido la vulnerabilidad en Cisco SD-WAN Cloud, administrado por el fabricante, mediante la versión 20.15.605. En este caso no es necesaria ninguna intervención por parte del cliente.

No existen soluciones alternativas que corrijan esta vulnerabilidad. Como medida de mitigación temporal, Cisco recomienda impedir el acceso al sistema desde redes no seguras y limitar las conexiones a direcciones, puertos y protocolos de confianza.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76504](https://www.cve.org/CVERecord?id=CVE-2026-76504) | Crítica | Sí | Cisco |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-catalyst-sd-wan-manager-de-cisco).
