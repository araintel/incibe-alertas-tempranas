---
titulo: "Boletín mensual de seguridad de SAP de octubre de 2026"
slug: "boletin-mensual-de-seguridad-de-sap-de-octubre-de-2026"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Control de acceso", "Inyección", "SAP", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-89107", "CVE-2026-89108", "CVE-2026-89110", "CVE-2026-89111"]
territorio: "Internacional"
identificador: "INCIBE-2026-739"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-mensual-de-seguridad-de-sap-de-octubre-de-2026"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-739 de importancia crítica (5 sobre 5).**

## Recursos afectados

El boletín incluye vulnerabilidades en las siguientes versiones y productos:

SAP Cloud SDK for Python, versiones anteriores a 0.45.2.

SAP NetWeaver Visual Composer, VC70RUNTIME 7.50.

SAP S/4HANA, S4CORE 105, 106, 107, 108 y 109.

SAP Manufacturing Integration and Intelligence, XMII 15.4 y 15.5.

SAP Commerce Cloud, COM_CLOUD 2211-JDK21.

SAP NetWeaver, SAP Web Dispatcher, SAP Kernel, SAP Content Server y componentes de SAP HANA afectados enumerados en el boletín.

SAP ABAP Platform, KERNEL 7.93 y 9.16.

CLA Assistant, versiones 2.13.1 y anteriores.

SAP NetWeaver Application Server for ABAP, versiones SAP_BASIS afectadas.

SAP NetWeaver ABAP Platform, versiones S4CRM, S4CEXT y BBPCRM afectadas.

SAP NetWeaver Enterprise Portal, EP-ADMIN 7.50 y EP-RUNTIME 7.50.

SAPUI5, versiones SAP_UI y UI_700 afectadas.

Yeoman-UI, versiones 1.25.1 y anteriores.

SAP Global Trade Services, GTSCORE 200 y 300.

SAP Cloud Security Services Integration Library, versiones iguales o posteriores a la 3.6.6 y anteriores a la 4.1.1.

SAP Cloud Connector, SAP_CLOUD_CONNECTOR 2.0.

## Descripción

SAP ha publicado 22 vulnerabilidades: 4 de severidad crítica, 3 de severidad alta, 14 de severidad media y una de severidad baja que, en caso de ser explotadas, podrían permitir la exfiltración de credenciales, la ejecución de código, el acceso a operaciones restringidas, la creación de cuentas con privilegios de administrador, inyecciones SQL, denegaciones de servicio, divulgación de información y Cross-Site Scripting (XSS).

## Solución

SAP recomienda acceder al portal de soporte y aplicar prioritariamente las notas de seguridad y actualizaciones correspondientes a cada producto.

Para las vulnerabilidades críticas se recomienda:

Actualizar SAP Cloud SDK for Python a la versión 0.45.2 o posterior.

Aplicar la nota de seguridad 3797111 en SAP NetWeaver Visual Composer. Como medida temporal, puede habilitarse la lista de servicios de datos permitidos indicada por SAP.

Aplicar la nota de seguridad 3805589 en SAP S/4HANA. Como medida temporal, puede desactivarse el servicio OData afectado, aunque esto impedirá añadir, modificar o eliminar reglas de sustitución o validación desde las aplicaciones Fiori relacionadas.

Aplicar la nota de seguridad 3798788 en SAP Manufacturing Integration and Intelligence.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-89111](https://www.cve.org/CVERecord?id=CVE-2026-89111) | Crítica | No | SAP |
| [CVE-2026-89110](https://www.cve.org/CVERecord?id=CVE-2026-89110) | Crítica | No | SAP |
| [CVE-2026-89107](https://www.cve.org/CVERecord?id=CVE-2026-89107) | Crítica | No | SAP |
| [CVE-2026-89108](https://www.cve.org/CVERecord?id=CVE-2026-89108) | Crítica | No | SAP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-mensual-de-seguridad-de-sap-de-octubre-de-2026).
