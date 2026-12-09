---
titulo: "Múltiples vulnerabilidades en productos de SAP"
slug: "multiples-vulnerabilidades-en-productos-de-sap"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Control de acceso", "ERP", "Inyección", "SAP", "Vulnerabilidad"]
cve: ["CVE-2026-109795", "CVE-2026-111497", "CVE-2026-120161", "CVE-2026-120164", "CVE-2026-120166", "CVE-2026-120171", "CVE-2026-120172", "CVE-2026-40477", "CVE-2026-40478", "CVE-2026-41901", "CVE-2026-91403"]
territorio: "Internacional"
identificador: "INCIBE-2026-994"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-sap"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-994 de importancia crítica (5 sobre 5).**

## Recursos afectados

Productos y versiones indicados en las notas de diciembre, agrupados por componente.

SAP Commerce Cloud (yForms) (COM_CLOUD 2211-JDK21).

SAP BTP Kyma Runtime (API Gateway) (<= 3.12.1).

S4CRM (S4CRM 204, 205, 206, S4CEXT 107, 108, 109, BBPCRM 713, 714).

SEEBURGER BIS (bundled with SAP Global Trade Services) (SEEBISGTS 6.7).

SAP Cloud SDK for JavaScript (>=1.41.0 <4.9.2).

SAP HANA (network protocol handler) (HDB 2.00).

SAP Commerce Cloud (COM_CLOUD 2211-JDK21).

SAP Web Dispatcher (SAP Extended Passport (EPP) Processing) (HDB 2.00, WEBDISP 7.22_EXT, 7.53, 7.54, 7.77, 7.93, XS_ADVANCED_RUNTIME 1.00, SAP_EXTENDED_APP_SERVICES 1, CONTSERV 7.53, 7.54).

SAP NetWeaver (Internet Graphics Service) (BC-FES-IGS 7.20EXT, 7.20_EX2, 7.53, 7.54, 7.81, 9.16).

SAP NetWeaver Application Server ABAP and ABAP Platform (Internet Communication Manager) (SAP_BASIS 700, SAP_BASIS 701, SAP_BASIS 702, SAP_BASIS 731, SAP_BASIS 740, SAP_BASIS 750, SAP_BASIS 751, SAP_BASIS 752, SAP_BASIS 753, SAP_BASIS 754, SAP_BASIS 755, SAP_BASIS 756, SAP_BASIS 757, SAP_BASIS 758, SAP_BASIS 816).

SAP NetWeaver AS Java (Adobe Document Services) (ADSSAP 7.50).

SAP Extended Passport (EPP) Processing (KRNL64NUC 7.22, 7.22EXT, KRNL64UC 7.22, 7.22EXT, 7.53, WEBDISP 7.22_EXT, 7.53, 7.54, 7.77, 7.93, 9.16, XS_ADVANCED_RUNTIME 1.00, KERNEL 7.22, 7.53, 7.54, 7.77, 7.93, 9.16, 9.19, 9.20, 9.21).

SAP NetWeaver (CommonCryptoLib) (KRNL64NUC 7.22, 7.22EXT, KRNL64UC 7.22, 7.22EXT, 7.53, 8.04, WEBDISP 7.22_EXT, 7.53, 7.54, 7.77, 7.93, 9.16, CONTSERV 7.53, 7.54, CRYPTOLIB 8, KERNEL 7.22, 7.53, 7.54, 7.77, 7.93, 8.04, 9.16, 9.20, 9.21).

SAP IQ (SAP_IQ_CORE SP05 16.1, SP00 16.2).

SAP SQL Anywhere (SYBASE_SQL_ANYWHERE_SERVER 17.0).

SAP HANA and SAP HANA Cloud (HDB 2.00, 4.0).

SAP Gateway (KRNL64NUC 7.22, 7.22EXT, KRNL64UC 7.22, 7.22EXT, 7.53, 8.04, KERNEL 7.22, 7.53, 7.54, 7.77, 7.93, 8.04, 9.16, 9.20, 9.21).

SAP NetWeaver (Message Server) (KRNL64NUC 7.22, 7.22EXT, KRNL64UC 7.22, 7.22EXT, 7.53, 8.04, KERNEL 7.22, 7.53, 7.54, 7.77,…

## Descripción

SAP ha publicado 32 notas de seguridad nuevas y 2 avisos en GitHub, y ha actualizado 4 notas anteriores. Las 38 publicaciones, 8 de prioridad crítica, 13 altas y 17 medias, reúnen 61 vulnerabilidades distintas, 11 de severidad crítica, 19 altas, 28 medias y 3 bajas por CVSS. Su explotación podría permitir el acceso a funciones restringidas, la ejecución de código, la modificación de datos o la interrupción de servicios.

## Solución

Aplicar las correcciones y configuraciones de cada nota del boletín de seguridad de diciembre de SAP según el componente instalado. Priorizar yForms (3847861), Kyma (3850693), S4CRM (3834842), SEEBURGER BIS (3848885), HANA (3804938), Commerce Cloud (3846764 y 3854530) y Web Dispatcher (3808549). Actualizar el generador OpenAPI de SAP Cloud SDK para JavaScript a 4.9.2 o posterior. Revisar también las 4 notas modificadas aunque se hubieran aplicado anteriormente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-120171](https://www.cve.org/CVERecord?id=CVE-2026-120171) | Crítica | No | SAP |
| [CVE-2026-120164](https://www.cve.org/CVERecord?id=CVE-2026-120164) | Crítica | No | SAP |
| [CVE-2026-109795](https://www.cve.org/CVERecord?id=CVE-2026-109795) | Crítica | No | SAP |
| [CVE-2026-40477](https://www.cve.org/CVERecord?id=CVE-2026-40477) | Crítica | No | SAP |
| [CVE-2026-40478](https://www.cve.org/CVERecord?id=CVE-2026-40478) | Crítica | No | SAP |
| [CVE-2026-41901](https://www.cve.org/CVERecord?id=CVE-2026-41901) | Crítica | No | SAP |
| [CVE-2026-120166](https://www.cve.org/CVERecord?id=CVE-2026-120166) | Crítica | No | SAP |
| [CVE-2026-120172](https://www.cve.org/CVERecord?id=CVE-2026-120172) | Crítica | No | SAP |
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | SAP |
| [CVE-2026-120161](https://www.cve.org/CVERecord?id=CVE-2026-120161) | Crítica | No | SAP |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | SAP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-sap).
