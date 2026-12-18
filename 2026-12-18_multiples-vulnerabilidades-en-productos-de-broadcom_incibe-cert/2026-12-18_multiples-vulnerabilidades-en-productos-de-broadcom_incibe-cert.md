---
titulo: "Múltiples vulnerabilidades en productos de Broadcom"
slug: "multiples-vulnerabilidades-en-productos-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Cloud", "Código arbitrario", "Desbordamiento", "Divulgación de información", "Inyección", "Permisos", "Software", "SSRF", "Virtualización", "VMware", "Vulnerabilidad"]
cve: ["CVE-2026-126533", "CVE-2026-149556", "CVE-2026-149557", "CVE-2026-149558"]
territorio: "Internacional"
identificador: "INCIBE-2026-1049"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-2"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1049 de importancia crítica (5 sobre 5).**

## Recursos afectados

VMSA-2026-0012:

VMware ESX 8.0 y VMware vCenter 8.0.

VMware Workstation y VMware Fusion 26H1 y 26H1u1. VMware Remote Console 13.x sin corregir.

VMware Cloud Foundation y VMware vSphere Foundation 9.0.x.x y 9.1.x.x, componentes ESX y vCenter. VMware Cloud Foundation 5.x con esos componentes.

VMware Telco Cloud Platform 5.0.x y 5.1.x con ESX. Con vCenter, VMware Telco Cloud Platform 3.0, 4.x, 5.0.x, 5.1.x y 5.2, así como VMware Telco Cloud Infrastructure 3.0.

VMSA-2026-0013:

VMware vSphere Supervisor 8.x, así como Supervisor en VMware Cloud Foundation 5.x y 9.1.x y VMware vSphere Foundation 9.1.x.

VMware Data Services Manager 2.x y el componente incluido en VMware Cloud Foundation 5.x y 9.x.x y VMware vSphere Foundation 9.x.x.

VMware Telco Cloud Platform 5.x con TKGm y vSphere Kubernetes release 1.33.x, 1.34.x, 1.35.x, 1.36.x y 1.37.x.

## Descripción

Ankur Saini, Jaeyeong Lee, Stan S, c4oy1zz, Xusheng Li y Gyan, entre otros investigadores, han informado sobre vulnerabilidades en productos VMware. Broadcom ha publicado 2 boletines que reúnen 14 vulnerabilidades, 4 de severidad crítica, 8 altas y 2 medias. Un atacante con privilegios de administrador en una máquina virtual podría ejecutar código en el equipo anfitrión. En los entornos Kubernetes afectados, un usuario que pudiera crear o modificar objetos podría obtener acceso a todo el clúster. Otros fallos podrían permitir la ejecución de comandos, el acceso a información sensible o la alteración de archivos.

## Solución

Actualizaciones de VMSA-2026-0012:

VMware Workstation y Fusion. Instalar 26H2. Para VMware Remote Console, instalar 13.1.2.

VMware ESX 8.0. Instalar ESXi80U3m-25926933. Para VMware vCenter 8.0, instalar 8.0 U3n.

VMware Cloud Foundation y VMware vSphere Foundation 9.1.x.x. Aplicar ESXi-9.1.2.0-25946735 y vCenter 9.1.2.0100.

En la rama 9.0.x.x de ambas plataformas, aplicar ESXi-9.0.2.0200-25953133. El parche de vCenter sigue pendiente. Consultar la tabla de VMSA-2026-0012 para comprobar su disponibilidad.

VMware Cloud Foundation 5.x. Aplicar 5.2.5 para ESX y el parche asíncrono 8.0 U3n para vCenter según KB344935. Para las plataformas Telco afectadas por este boletín, seguir KB467817.

Medidas provisionales de VMSA-2026-0013:

Mientras se publican los parches, aplicar la medida correspondiente al componente. Comprobar si vSphere Supervisor está habilitado, incluso si se activó de forma indirecta al configurar VCF Automation.

vSphere Supervisor. Seguir KB467719. En Kubernetes 1.32 o 1.33, preparar la migración a 1.34 o posterior para poder aplicar los próximos parches.

VMware Data Services Manager. Seguir KB467771.

VMware Telco Cloud Platform con TKGm. Seguir KB467929.

vSphere Kubernetes release. Seguir KB467718.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-149556](https://www.cve.org/CVERecord?id=CVE-2026-149556) | Crítica | No | BROADCOM |
| [CVE-2026-149557](https://www.cve.org/CVERecord?id=CVE-2026-149557) | Crítica | No | BROADCOM |
| [CVE-2026-149558](https://www.cve.org/CVERecord?id=CVE-2026-149558) | Crítica | No | BROADCOM |
| [CVE-2026-126533](https://www.cve.org/CVERecord?id=CVE-2026-126533) | Crítica | No | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-2).
