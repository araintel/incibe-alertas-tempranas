---
titulo: "Múltiples vulnerabilidades en VMware Avi Load Balancer de Broadcom"
slug: "multiples-vulnerabilidades-en-vmware-avi-load-balancer-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-15 00:00:00"
fecha_publicacion_iso: "2026-07-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Aviso", "Código arbitrario", "Escalada de privilegios", "Explotación de Vulnerabilidades de software", "VMware"]
cve: ["CVE-2026-47865", "CVE-2026-47866", "CVE-2026-47867", "CVE-2026-47868", "CVE-2026-47869", "CVE-2026-47870", "CVE-2026-47871"]
territorio: "Internacional"
identificador: "INCIBE-2026-492"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-vmware-avi-load-balancer-de-broadcom"
---


**INCIBE-CERT publicó el 15 de julio de 2026 el aviso INCIBE-2026-492 de importancia crítica (5 sobre 5).**

## Recursos afectados

VMware Avi Load Balancer 32.1.1;

VMware Avi Load Balancer versiones 31.1.1 a 31.2.2;

VMware Avi Load Balancer versiones 30.2.1 a 30.2.6;

VMware Avi Load Balancer versiones 22.1.1 a 22.1.7.

## Descripción

Broadcom ha publicado 7 vulnerabilidades en VMware Avi Load Balancer, de las cuales 1 es de severidad crítica y 6 de severidad alta. La explotación exitosa de estas vulnerabilidades podría permitir a un atacante eludir los mecanismos de autenticación, ejecutar código arbitrario de forma remota, escalar privilegios o realizar ataques de recorrido de directorios, comprometiendo la confidencialidad, integridad y disponibilidad de los sistemas afectados

## Solución

El fabricante recomienda actualizar el VMware Avi Load Balancer a una versión corregida:

32.1.2;

31.2.2-2p3 para la rama 31.x;

30.2.7 para la rama 30.x.

Los sistemas que ejecuten la rama 22.1.x deberán actualizarse, al menos, a la versión 30.2.7 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-47865](https://www.cve.org/CVERecord?id=CVE-2026-47865) | Crítica | No | Broadcom |
| [CVE-2026-47866](https://www.cve.org/CVERecord?id=CVE-2026-47866) | Alta | No | Broadcom |
| [CVE-2026-47867](https://www.cve.org/CVERecord?id=CVE-2026-47867) | Alta | No | Broadcom |
| [CVE-2026-47868](https://www.cve.org/CVERecord?id=CVE-2026-47868) | Alta | No | Broadcom |
| [CVE-2026-47869](https://www.cve.org/CVERecord?id=CVE-2026-47869) | Alta | No | Broadcom |
| [CVE-2026-47870](https://www.cve.org/CVERecord?id=CVE-2026-47870) | Alta | No | Broadcom |
| [CVE-2026-47871](https://www.cve.org/CVERecord?id=CVE-2026-47871) | Alta | No | Broadcom |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-vmware-avi-load-balancer-de-broadcom).
