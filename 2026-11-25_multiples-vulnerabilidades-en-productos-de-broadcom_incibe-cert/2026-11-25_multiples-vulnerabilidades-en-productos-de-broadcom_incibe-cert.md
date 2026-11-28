---
titulo: "Múltiples vulnerabilidades en productos de Broadcom"
slug: "multiples-vulnerabilidades-en-productos-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-25 00:00:00"
fecha_publicacion_iso: "2026-11-25T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Control de acceso", "Desbordamiento", "RCE", "Virtualización", "VMware", "Vulnerabilidad"]
cve: ["CVE-2026-123903", "CVE-2026-123910", "CVE-2026-123911", "CVE-2026-123912", "CVE-2026-123914", "CVE-2026-123915"]
territorio: "Internacional"
identificador: "INCIBE-2026-949"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-1"
---


**INCIBE-CERT publicó el 25 de noviembre de 2026 el aviso INCIBE-2026-949 de importancia crítica (5 sobre 5).**

## Recursos afectados

VMware vCenter y VMware ESX/ESXi en las ramas 7.0, 8.0, 9.0 y 9.1 indicadas en la matriz del fabricante.

VMware Cloud Foundation 5.x y las plataformas que incorporan los componentes 9.0.x.x o 9.1.x.x afectados, incluida VMware vSphere Foundation.

VMware Telco Cloud Platform 3.0, 4.x, 5.0.x, 5.1.x y 5.2, y VMware Telco Cloud Infrastructure 3.0, según el componente instalado.

VMware Workstation y VMware Fusion 25H2.

VMware Tools 11.x, 12.x y 13.x para Windows y Linux.

VMware Avi Load Balancer de las ramas 22.1, 30, 31 y 32.1. El intervalo afectado depende del CVE.

## Descripción

Investigadores de varias organizaciones han informado a Broadcom sobre 23 vulnerabilidades en productos VMware, 4 de severidad crítica, 5 altas, 11 medias y 3 bajas, según la puntuación máxima de cada CVE. Un atacante con acceso de red podría eludir la autenticación de vCenter o ejecutar código en un servidor ESX. En Workstation y Fusion, un administrador de una máquina virtual también podría llegar a ejecutar código en el equipo anfitrión.

## Solución

vCenter: aplicar 9.1.2, 9.0.2.0300 u 8.0 U3m, según la rama. Para vCenter 7.0 con soporte extendido, contactar con Broadcom.

ESX/ESXi: aplicar ESXi-9.1.2.0-25946735, ESXi-9.0.2.0200-25953133 o ESXi80U3m-25926933, según la rama. En ESXi 8.0, la KB463535 recoge una mitigación temporal para las 2 vulnerabilidades críticas del servicio de filtrado de E/S. En la rama 9.0 quedan pendientes las correcciones de [CVE-2026-123914](https://www.cve.org/CVERecord?id=CVE-2026-123914) y [CVE-2026-123915](https://www.cve.org/CVERecord?id=CVE-2026-123915).

Workstation y Fusion: actualizar a 26H1u1. Para Cloud Foundation 5.x, aplicar 5.2.5. Para los despliegues Telco, seguir la KB463501. Para ESX 7.0 con soporte extendido, contactar con Broadcom.

VMware Tools: aplicar 13.1.10.0 para la rama 13 o 12.5.6.0 para las ramas 11 y 12. En Linux, comprobar la versión que suministra el distribuidor.

Avi Load Balancer: consultar la fila de la versión desplegada en la matriz de Broadcom. Las correcciones varían incluso dentro de una misma rama.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123903](https://www.cve.org/CVERecord?id=CVE-2026-123903) | Crítica | No | BROADCOM |
| [CVE-2026-123910](https://www.cve.org/CVERecord?id=CVE-2026-123910) | Crítica | No | BROADCOM |
| [CVE-2026-123911](https://www.cve.org/CVERecord?id=CVE-2026-123911) | Crítica | No | BROADCOM |
| [CVE-2026-123912](https://www.cve.org/CVERecord?id=CVE-2026-123912) | Crítica | No | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-1).
