---
titulo: "[Actualización 28/10/2026] Múltiples vulnerabilidades en productos de HPE"
slug: "actualizacion-28-10-2026-multiples-vulnerabilidades-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Denegación de servicio - DoS - DDoS", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-79844", "CVE-2026-79845", "CVE-2026-79846", "CVE-2026-79847", "CVE-2026-79848", "CVE-2026-79849", "CVE-2026-79850", "CVE-2026-79851", "CVE-2026-79852", "CVE-2026-79853", "CVE-2026-79854", "CVE-2026-79855", "CVE-2026-79856", "CVE-2026-79857", "CVE-2026-79858", "CVE-2026-79859", "CVE-2026-79860", "CVE-2026-79861", "CVE-2026-79862", "CVE-2026-79863", "CVE-2026-79864", "CVE-2026-79865", "CVE-2026-79866", "CVE-2026-79867", "CVE-2026-79868", "CVE-2026-79869", "CVE-2026-79870", "CVE-2026-79871", "CVE-2026-79872", "CVE-2026-79873", "CVE-2026-79874", "CVE-2026-79875", "CVE-2026-79876"]
territorio: "Internacional"
identificador: "INCIBE-2026-789"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-4"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-789 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Networking Wireless Operating SystemsMobility Conductors, Mobility Controllers, Mobility Gateways y puntos de acceso con:AOS-10.8: 10.8.1.1 y anteriores de la rama.

AOS-10.7: 10.7.2.6 y anteriores de la rama.

AOS-10.4: 10.4.1.13 y anteriores de la rama.

AOS-8.13: 8.13.3.0 y anteriores de la rama.

AOS-8.10: 8.10.0.23 y anteriores de la rama.

Productos que incorporan PHP vulnerableClearPass Policy Manager: 6.14.1 y anteriores y 6.11.16 y anteriores, sin los parches específicos de PHP. Las versiones fuera de soporte deben considerarse potencialmente afectadas.

HPE Data Management Framework 7: DMF_Suite_4.10-rhel810.

HPE Private Cloud AI: v1.11.0, 1.12.1 y 2026.07.01.

Cray ClusterStor Data Services: 7.2 y 7.3.

## Descripción

El equipo de investigación interna de HPE Networking y diversos investigadores, entre ellos moonv...

## Solución

Actualizar AOS a la versión corregida de su rama o una posterior:

AOS-10.8: 10.8.1.2.

AOS-10.7: 10.7.2.7.

AOS-10.4: 10.4.1.14.

AOS-8.13: 8.13.3.1.

AOS-8.10: 8.10.0.24.

Para ClearPass, instalar el Hotfix Patch to Address PHP Vulnerabilities [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) and [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) correspondiente a 6.14.1 o 6.11.16. Actualizar únicamente a esas versiones base no corrige completamente las vulnerabilidades.

Las actualizaciones están disponibles en el portal de soporte de HPE Networking.

El boletín general no especifica versiones corregidas para Data Management Framework 7, Private Cloud AI o Cray ClusterStor Data Services. Consultar con el soporte de HPE.

Mientras se aplican las correcciones, restringir las interfaces de administración a una VLAN dedicada y mediante políticas de cortafuegos. En ClearPass, limitar también la exposición pública de los portales de invitados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-79844](https://www.cve.org/CVERecord?id=CVE-2026-79844) | Crítica | No | HPE |
| [CVE-2026-79845](https://www.cve.org/CVERecord?id=CVE-2026-79845) | Crítica | No | HPE |
| [CVE-2026-79846](https://www.cve.org/CVERecord?id=CVE-2026-79846) | Crítica | No | HPE |
| [CVE-2026-79847](https://www.cve.org/CVERecord?id=CVE-2026-79847) | Crítica | No | HPE |
| [CVE-2026-79848](https://www.cve.org/CVERecord?id=CVE-2026-79848) | Crítica | No | HPE |
| [CVE-2026-79849](https://www.cve.org/CVERecord?id=CVE-2026-79849) | Crítica | No | HPE |
| [CVE-2026-79850](https://www.cve.org/CVERecord?id=CVE-2026-79850) | Crítica | No | HPE |
| [CVE-2026-79851](https://www.cve.org/CVERecord?id=CVE-2026-79851) | Crítica | No | HPE |
| [CVE-2026-79852](https://www.cve.org/CVERecord?id=CVE-2026-79852) | Crítica | No | HPE |
| [CVE-2026-79853](https://www.cve.org/CVERecord?id=CVE-2026-79853) | Crítica | No | HPE |
| [CVE-2026-79854](https://www.cve.org/CVERecord?id=CVE-2026-79854) | Crítica | No | HPE |
| [CVE-2026-79855](https://www.cve.org/CVERecord?id=CVE-2026-79855) | Crítica | No | HPE |
| [CVE-2026-79856](https://www.cve.org/CVERecord?id=CVE-2026-79856) | Crítica | No | HPE |
| [CVE-2026-79857](https://www.cve.org/CVERecord?id=CVE-2026-79857) | Crítica | No | HPE |
| [CVE-2026-79858](https://www.cve.org/CVERecord?id=CVE-2026-79858) | Crítica | No | HPE |
| [CVE-2026-79859](https://www.cve.org/CVERecord?id=CVE-2026-79859) | Crítica | No | HPE |
| [CVE-2026-79860](https://www.cve.org/CVERecord?id=CVE-2026-79860) | Crítica | No | HPE |
| [CVE-2026-79861](https://www.cve.org/CVERecord?id=CVE-2026-79861) | Crítica | No | HPE |
| [CVE-2026-79862](https://www.cve.org/CVERecord?id=CVE-2026-79862) | Crítica | No | HPE |
| [CVE-2026-79863](https://www.cve.org/CVERecord?id=CVE-2026-79863) | Crítica | No | HPE |
| [CVE-2026-79864](https://www.cve.org/CVERecord?id=CVE-2026-79864) | Crítica | No | HPE |
| [CVE-2026-79865](https://www.cve.org/CVERecord?id=CVE-2026-79865) | Crítica | No | HPE |
| [CVE-2026-79866](https://www.cve.org/CVERecord?id=CVE-2026-79866) | Crítica | No | HPE |
| [CVE-2026-79867](https://www.cve.org/CVERecord?id=CVE-2026-79867) | Crítica | No | HPE |
| [CVE-2026-79868](https://www.cve.org/CVERecord?id=CVE-2026-79868) | Crítica | No | HPE |
| [CVE-2026-79869](https://www.cve.org/CVERecord?id=CVE-2026-79869) | Crítica | No | HPE |
| [CVE-2026-79870](https://www.cve.org/CVERecord?id=CVE-2026-79870) | Crítica | No | HPE |
| [CVE-2026-79871](https://www.cve.org/CVERecord?id=CVE-2026-79871) | Crítica | No | HPE |
| [CVE-2026-79872](https://www.cve.org/CVERecord?id=CVE-2026-79872) | Crítica | No | HPE |
| [CVE-2026-79873](https://www.cve.org/CVERecord?id=CVE-2026-79873) | Crítica | No | HPE |
| [CVE-2026-79874](https://www.cve.org/CVERecord?id=CVE-2026-79874) | Crítica | No | HPE |
| [CVE-2026-79875](https://www.cve.org/CVERecord?id=CVE-2026-79875) | Crítica | No | HPE |
| [CVE-2026-79876](https://www.cve.org/CVERecord?id=CVE-2026-79876) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-4).
