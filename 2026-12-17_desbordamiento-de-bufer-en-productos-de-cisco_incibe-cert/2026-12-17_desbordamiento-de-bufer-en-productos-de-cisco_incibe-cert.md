---
titulo: "Desbordamiento de búfer en productos de Cisco"
slug: "desbordamiento-de-bufer-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Código arbitrario", "Comunicaciones y redes", "Cortafuego", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Explotación", "RCE", "Remoto", "Software", "VPN", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-131524"]
territorio: "Internacional"
identificador: "INCIBE-2026-1038"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-cisco-0"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1038 de importancia crítica (5 sobre 5).**

## Recursos afectados

Dispositivos que ejecuten una versión vulnerable de los siguientes productos y tengan habilitada la VPN SSL o la VPN de acceso remoto IKEv2 con servicios de cliente.

Cisco Secure Firewall Adaptive Security Appliance (ASA) Software.

Cisco Secure Firewall Threat Defense (FTD) Software.

Cisco Secure Firewall Management Center (FMC) Software no está afectado.

## Descripción

Cisco ha publicado 1 vulnerabilidad de severidad crítica en el servidor web VPN de Cisco Secure Firewall ASA y FTD. Un atacante remoto sin autenticar podría provocar una denegación de servicio o ejecutar código arbitrario con privilegios de root y tomar el control del dispositivo.

Cisco tiene constancia de la explotación activa de [CVE-2026-131524](https://www.cve.org/CVERecord?id=CVE-2026-131524) desde noviembre de 2026. El 16 de diciembre, CISA la incorporó a su catálogo de vulnerabilidades explotadas conocidas (KEV).

## Solución

Actualizar de inmediato. Cisco no ha identificado medidas alternativas que corrijan esta vulnerabilidad. En Cisco Software Checker, seleccionar el producto e introducir la versión instalada para comprobar si está afectada y consultar la primera versión corregida (First Fixed).

Primeras versiones que corrigen [CVE-2026-131524](https://www.cve.org/CVERecord?id=CVE-2026-131524)

Cisco remite a la actualización de seguridad de septiembre de 2026. Las versiones se indican por rama.

ASA. Para 9.16 y anteriores, 9.16.4.103. En el resto de las ramas, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 o 9.24.1.26, según corresponda.

FTD. Para 7.0 y anteriores, 7.0.10. En el resto de las ramas, 7.2.12, 7.4.8, 7.6.6, 7.7.13, 10.0.2 o 10.1.0, según corresponda.

Actualización recomendada para cubrir también otros fallos de VPN SSL

Las versiones de septiembre no incluyen todas las correcciones del boletín de VPN SSL del 16 de diciembre. Para cubrir también esos fallos, Cisco recomienda seguir las indicaciones de ese boletín.

ASA. Actualizar a 9.20.4.54, 9.22.3.50 o 9.24.10.3, según la rama. Migrar las instalaciones 9.18 y anteriores o 9.23 a una rama corregida.

FTD 7.4 y 7.6. Aplicar los parches 7.4.12-HZ-3 y 7.6.10-ES-1, respectivamente. Cisco prevé publicar 7.4.13 y 7.6.11 en enero de 2027.

FTD 10.1. Aplicar 10.1.1-F-2 en las plataformas Secure Firewall de la serie 200 y 10.1.1-E-1 en las demás.

FTD 7.2 y anteriores, 7.7 y 10.0. Migrar a una versión corregida.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-131524](https://www.cve.org/CVERecord?id=CVE-2026-131524) | Crítica | Sí | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-cisco-0).
