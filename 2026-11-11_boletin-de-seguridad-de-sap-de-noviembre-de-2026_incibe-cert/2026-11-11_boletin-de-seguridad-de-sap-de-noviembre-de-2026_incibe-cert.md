---
titulo: "Boletín de seguridad de SAP de noviembre de 2026"
slug: "boletin-de-seguridad-de-sap-de-noviembre-de-2026"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "SAP", "Vulnerabilidad"]
cve: ["CVE-2026-109795", "CVE-2026-109798", "CVE-2026-109803", "CVE-2026-120017", "CVE-2026-76964", "CVE-2026-76965", "CVE-2026-89103", "CVE-2026-89119", "CVE-2026-89126"]
territorio: "Internacional"
identificador: "INCIBE-2026-847"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-sap-de-noviembre-de-2026"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-847 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las vulnerabilidades críticas afectan a los siguientes productos y componentes sin las correcciones correspondientes.

SAP NetWeaver AS ABAP (Internet Communication Manager, ICM) — KRNL64UC 7.53 y KERNEL 7.53, 7.54, 7.77, 7.93, 9.16, 9.18 y 9.20.

SAP Web Dispatcher, incluido el integrado en SAP HANA XS Classic y XS Advanced — WEBDISP 7.53, 7.54, 7.77, 7.93 y 9.16, HDB 2.00, XS_ADVANCED_RUNTIME 1.00, SAP_EXTENDED_APP_SERVICES 1 y las versiones de KRNL64UC y KERNEL indicadas para ICM.

SAP Gateway — KRNL64NUC 7.22 y 7.22EXT, KRNL64UC 7.22, 7.22EXT, 7.53 y 8.04, y KERNEL 7.22, 7.53, 7.54, 7.77, 7.93, 8.04, 9.16, 9.20 y 9.21.

SAP NetWeaver AS ABAP y ABAP Platform (proveedor de servicios SAML 2.0) — SAP_BASIS 702, 731, 740, 750 a 758, 816 y 920 a 922.

SAP NetWeaver Knowledge Management (XML Forms) — KMC-CM 7.50.

SAP NetWeaver y ABAP Platform (Application Server ABAP) — KRNL64NUC 7.22 y 7.22EXT, KRNL64UC 7.22, 7.22EXT y 7.53, y KERNEL 7.22, 7.53, 7.54, 7.77, 7.93 y 9.16.

S4CRM — S4CRM 204 a 206, S4CEXT 107 a 109 y BBPCRM 713 y 714.

SAP Web Dispatcher e ICM (nota 3804858) — WEBDISP 7.93 y 9.16, XS_ADVANCED_RUNTIME 1.00 y KERNEL 7.93, 9.16, 9.20 y 9.21.

SAP BusinessObjects Business Intelligence Platform (Web Intelligence) — ENTERPRISE 430, 2025 y 2027.

Para ICM2SHELL, comprobar también los núcleos afectados desde la versión 7.40 que estén fuera de mantenimiento y las instalaciones de doble pila que ejecuten ABAP. La exposición depende de la versión del núcleo y de su nivel de parche.

## Descripción

SAP ha publicado 35 nuevas notas de seguridad, 4 avisos en GitHub y 3 revisiones de notas anteriores. El boletín incluye 9 vulnerabilidades de severidad crítica, 4 de ellas con una puntuación CVSS de 10,0.

Onapsis Research Labs ha identificado ICM2SHELL, dos vulnerabilidades en ICM y SAP Web Dispatcher que permiten ejecutar código arbitrario sin autenticación o provocar una denegación de servicio.

## Solución

Aplicar las correcciones de las notas de seguridad de SAP para cada componente. Para ICM2SHELL, priorizar los ICM y Web Dispatcher accesibles desde Internet y actualizar cada instancia afectada, incluidos los Web Dispatcher autónomos y los integrados en SAP HANA XS.

Niveles de parche (PL) que corrigen ICM2SHELL:

Núcleo de SAP y Web Dispatcher — 7.53 PL 1616 o 1617 según la variante, 7.54 PL 710, 7.77 PL 914 y 9.16 PL 111.

Rama 7.93 — versión actualizada de Stack Kernel PL 401, PL 402 cuando SAP lo publique o PL 420 y posteriores. El PL 419 sigue afectado.

Núcleo de SAP 9.18 y 9.20 — 9.18 PL 37 y 9.20 PL 11 o 13 según la variante.

SAP HANA XS Classic — 2.00.079.11 o 2.00.089.05, según la rama.

SAP HANA XS Advanced — 1.0 SP05 Patch 4.

Seleccionar el parche corregido más reciente para cada rama y migrar los núcleos afectados fuera de mantenimiento a una versión compatible con soporte. Consultar las preguntas frecuentes de SAP sobre ICM2SHELL.

Medidas temporales para ICM2SHELL:

Si se aplaza la actualización, valorar el impacto sobre las integraciones y funciones interactivas antes de establecer icm/HTTP/support_websocket_upgrade=FALSE y reiniciar el componente.

Un Web Dispatcher actualizado a 7.53 PL 1629, 7.54 PL 723, 7.93 PL 430 o 9.16 PL 200, o a un nivel posterior de su rama, puede proteger los servidores a los que se acceda exclusivamente a través de él. La medida requiere que el Web Dispatcher opere fuera del modo PROT=ROUTER.

SAP Gateway (PROXYGATE):

Aplicar la nota SAP 3798345 en cada servidor de aplicaciones. Restringir los orígenes autorizados en prxyinfo y establecer gw/acl_mode_proxy=1 en las ramas para las que SAP indique este ajuste. Restringir el acceso de red al servicio a los equipos autorizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76964](https://www.cve.org/CVERecord?id=CVE-2026-76964) | Crítica | No | SAP |
| [CVE-2026-89126](https://www.cve.org/CVERecord?id=CVE-2026-89126) | Crítica | No | SAP |
| [CVE-2026-89103](https://www.cve.org/CVERecord?id=CVE-2026-89103) | Crítica | No | SAP |
| [CVE-2026-120017](https://www.cve.org/CVERecord?id=CVE-2026-120017) | Crítica | No | SAP |
| [CVE-2026-109803](https://www.cve.org/CVERecord?id=CVE-2026-109803) | Crítica | No | SAP |
| [CVE-2026-76965](https://www.cve.org/CVERecord?id=CVE-2026-76965) | Crítica | No | SAP |
| [CVE-2026-109795](https://www.cve.org/CVERecord?id=CVE-2026-109795) | Crítica | No | SAP |
| [CVE-2026-89119](https://www.cve.org/CVERecord?id=CVE-2026-89119) | Crítica | No | SAP |
| [CVE-2026-109798](https://www.cve.org/CVERecord?id=CVE-2026-109798) | Crítica | No | SAP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-sap-de-noviembre-de-2026).
