---
titulo: "Uso de memoria después de liberarla en productos de Red Hat"
slug: "uso-de-memoria-despues-de-liberarla-en-productos-de-red-hat"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-03 00:00:00"
fecha_publicacion_iso: "2026-11-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-826"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-memoria-despues-de-liberarla-en-productos-de-red-hat"
---


**INCIBE-CERT publicó el 3 de noviembre de 2026 el aviso INCIBE-2026-826 de importancia crítica (5 sobre 5).**

## Recursos afectados

Red Hat Enterprise Linux 8, 9 y 10 con un núcleo vulnerable y comunicaciones TCP/IPv4 habilitadas.

Red Hat OpenShift Container Platform 4.

Productos que dependan de ese núcleo de RHEL, como Red Hat OpenStack Platform y Red Hat Virtualization.

## Descripción

Red Hat ha publicado un aviso sobre una vulnerabilidad de severidad crítica en el subsistema IPv4 del núcleo Linux. Un atacante remoto sin autenticación podría aprovecharla para ejecutar código, sin interacción del usuario.

## Solución

Instalar los paquetes corregidos correspondientes a la rama de cada sistema. Para RHEL 8, los boletines facilitados incluyen:

RHSA-2026:93414: kernel 4.18.0-553.182.1.el8_10.

RHSA-2026:93415: kernel-rt 4.18.0-553.182.1.rt7.523.el8_10.

Reiniciar el sistema para activar el núcleo actualizado. Estas versiones son de RHEL 8; para RHEL 9, RHEL 10 y OpenShift, consultar la corrección específica en el boletín de Red Hat.

El filtrado de paquetes TCP/IPv4 con opciones IP puede reducir la exposición, pero no impide completamente la explotación y debe probarse por su posible impacto operativo. Deshabilitar MPTCP no mitiga el fallo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | RED HAT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-memoria-despues-de-liberarla-en-productos-de-red-hat).
