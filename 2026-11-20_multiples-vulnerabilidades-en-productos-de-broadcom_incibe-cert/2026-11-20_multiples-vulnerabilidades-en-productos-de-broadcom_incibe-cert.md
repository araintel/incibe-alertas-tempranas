---
titulo: "Múltiples vulnerabilidades en productos de Broadcom"
slug: "multiples-vulnerabilidades-en-productos-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-20 00:00:00"
fecha_publicacion_iso: "2026-11-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Escalada de privilegios", "Explotación", "Inyección", "Virtualización", "VMware", "Vulnerabilidad"]
cve: ["CVE-2026-123890"]
territorio: "Internacional"
identificador: "INCIBE-2026-925"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-0"
---


**INCIBE-CERT publicó el 20 de noviembre de 2026 el aviso INCIBE-2026-925 de importancia crítica (5 sobre 5).**

## Recursos afectados

VMware vCenter Server 7.0 y 8.0. También está afectado el componente vCenter de VMware Cloud Foundation 5.x, 9.0.x y 9.1.x y de VMware vSphere Foundation 9.0.x y 9.1.x.

VMware Telco Cloud Platform 3.0, 4.x, 5.0.x, 5.1.x y 5.2, y VMware Telco Cloud Infrastructure 3.0, por el componente vCenter.

SDDC Manager en VMware Cloud Foundation 5.x, 9.0.x y 9.1.x, y SDDC Manager o VCF Installer en los despliegues 9.0.x y 9.1.x indicados por el fabricante.

VMware Tools para Windows, ramas 12.3.x, 12.4.x, 12.5.x y 13.x anteriores a las correcciones indicadas.

## Descripción

Mandiant, Arnoldas Radisauskas y Noam Pomerantz han comunicado fallos recogidos por Broadcom en un boletín con 5 vulnerabilidades, 1 de severidad crítica, 2 altas y 2 medias. La crítica permitiría acceder a vCenter como administrador sin credenciales. Los demás fallos podrían permitir, según el componente y los privilegios previos, leer o modificar la base de datos, ejecutar comandos o elevar privilegios.

Mandiant ha confirmado que el grupo ARMORY CASTLE explotó la vulnerabilidad crítica de vCenter a principios de septiembre de 2026, antes de que se publicara la corrección.

## Solución

vCenter: aplicar 9.1.1.0200 en la rama 9.1, 9.0.2.0200 en la rama 9.0, 8.0 U3m en la rama 8.0 y la actualización 5.2.5 en VMware Cloud Foundation 5.x. Para vCenter 7.0 con soporte extendido, contactar con Broadcom.

VMware Telco Cloud Platform y Telco Cloud Infrastructure: aplicar vCenter 8.0 U3m conforme a la KB463116.

SDDC Manager y VCF Installer: aplicar 9.1.1.0200, 9.0.2.0100 o 5.2.5, según la rama y el componente.

VMware Tools para Windows: actualizar a 13.1.5.0 o 12.5.5 según la rama. Para Windows de 32 bits, el paquete 12.5.5 incluye la corrección 12.4.10.

Dar prioridad a vCenter y revisar las sesiones administrativas y las cuentas de inicio de sesión único creadas sin autorización.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123890](https://www.cve.org/CVERecord?id=CVE-2026-123890) | Crítica | Sí | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom-0).
