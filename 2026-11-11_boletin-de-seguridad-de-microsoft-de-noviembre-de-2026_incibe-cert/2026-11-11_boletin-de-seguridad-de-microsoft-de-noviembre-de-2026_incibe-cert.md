---
titulo: "Boletín de seguridad de Microsoft de noviembre de 2026"
slug: "boletin-de-seguridad-de-microsoft-de-noviembre-de-2026"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Microsoft", "RCE", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-109454", "CVE-2026-109467", "CVE-2026-112967", "CVE-2026-114146", "CVE-2026-114162", "CVE-2026-116928", "CVE-2026-116945", "CVE-2026-118740", "CVE-2026-119958", "CVE-2026-119990", "CVE-2026-120002", "CVE-2026-120779", "CVE-2026-124194", "CVE-2026-80095", "CVE-2026-85844", "CVE-2026-88218", "CVE-2026-88234", "CVE-2026-88243", "CVE-2026-95882", "CVE-2026-95901", "CVE-2026-95962", "CVE-2026-96067", "CVE-2026-96078", "CVE-2026-96157"]
territorio: "Internacional"
identificador: "INCIBE-2026-851"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-microsoft-de-noviembre-de-2026"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-851 de importancia crítica (5 sobre 5).**

## Recursos afectados

Outlook para Windows incluido en Microsoft 365 Apps para empresas, Office LTSC 2021 y Office LTSC 2024, en ediciones de 32 y 64 bits.

Windows y Windows Server, incluidos los componentes Windows Search, LDAP, Kerberos, DNS, DHCP, iSCSI, Xbox Live Networking Service, DirectMusic, Color Management, Media Foundation y Virtual Filtering Platform.

Microsoft Exchange Server, SQL Server, SharePoint Server y Azure DevOps Server.

Visual Studio Code, ASP.NET Core, Aspire Dashboard y Azure Privileged Identity Management (PIM), mediante Microsoft Graph.

Azure OpenAI, cuya corrección ha aplicado Microsoft en el servicio.

Consultar las ediciones, compilaciones y demás productos afectados en la guía de actualizaciones de Microsoft.

## Descripción

Microsoft ha publicado sus actualizaciones de seguridad de noviembre. Entre los fallos descritos figuran 23 vulnerabilidades críticas y una de severidad media en Outlook que se está explotando activamente. Los fallos podrían permitir ejecutar código, elevar privilegios o suplantar a usuarios.

## Solución

Aplicar las actualizaciones de noviembre correspondientes a cada producto y rama. Priorizar los equipos que utilizan Outlook para Windows y comprobar estas compilaciones:

Office LTSC 2021 a 16.0.14334.21048 o posterior.

Office LTSC 2024 a 16.0.17932.21140 o posterior.

Microsoft 365 Apps para empresas a la compilación corregida que corresponda al canal de actualización, según las notas de seguridad de Office.

Para Windows y los productos de servidor, seleccionar el paquete KB aplicable en la guía de MSRC. Actualizar Visual Studio Code a 1.145.3 o posterior y Aspire Dashboard a 13.6.5 o posterior. Microsoft ya ha aplicado la corrección de Azure OpenAI.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-124194](https://www.cve.org/CVERecord?id=CVE-2026-124194) | Media | Sí | MICROSOFT |
| [CVE-2026-109467](https://www.cve.org/CVERecord?id=CVE-2026-109467) | Crítica | No | MICROSOFT |
| [CVE-2026-120002](https://www.cve.org/CVERecord?id=CVE-2026-120002) | Crítica | No | MICROSOFT |
| [CVE-2026-112967](https://www.cve.org/CVERecord?id=CVE-2026-112967) | Crítica | No | MICROSOFT |
| [CVE-2026-116928](https://www.cve.org/CVERecord?id=CVE-2026-116928) | Crítica | No | MICROSOFT |
| [CVE-2026-116945](https://www.cve.org/CVERecord?id=CVE-2026-116945) | Crítica | No | MICROSOFT |
| [CVE-2026-119958](https://www.cve.org/CVERecord?id=CVE-2026-119958) | Crítica | No | MICROSOFT |
| [CVE-2026-119990](https://www.cve.org/CVERecord?id=CVE-2026-119990) | Crítica | No | MICROSOFT |
| [CVE-2026-85844](https://www.cve.org/CVERecord?id=CVE-2026-85844) | Crítica | No | MICROSOFT |
| [CVE-2026-88218](https://www.cve.org/CVERecord?id=CVE-2026-88218) | Crítica | No | MICROSOFT |
| [CVE-2026-88234](https://www.cve.org/CVERecord?id=CVE-2026-88234) | Crítica | No | MICROSOFT |
| [CVE-2026-88243](https://www.cve.org/CVERecord?id=CVE-2026-88243) | Crítica | No | MICROSOFT |
| [CVE-2026-95882](https://www.cve.org/CVERecord?id=CVE-2026-95882) | Crítica | No | MICROSOFT |
| [CVE-2026-95901](https://www.cve.org/CVERecord?id=CVE-2026-95901) | Crítica | No | MICROSOFT |
| [CVE-2026-96067](https://www.cve.org/CVERecord?id=CVE-2026-96067) | Crítica | No | MICROSOFT |
| [CVE-2026-96078](https://www.cve.org/CVERecord?id=CVE-2026-96078) | Crítica | No | MICROSOFT |
| [CVE-2026-96157](https://www.cve.org/CVERecord?id=CVE-2026-96157) | Crítica | No | MICROSOFT |
| [CVE-2026-120779](https://www.cve.org/CVERecord?id=CVE-2026-120779) | Crítica | No | MICROSOFT |
| [CVE-2026-114162](https://www.cve.org/CVERecord?id=CVE-2026-114162) | Crítica | No | MICROSOFT |
| [CVE-2026-118740](https://www.cve.org/CVERecord?id=CVE-2026-118740) | Crítica | No | MICROSOFT |
| [CVE-2026-109454](https://www.cve.org/CVERecord?id=CVE-2026-109454) | Crítica | No | MICROSOFT |
| [CVE-2026-114146](https://www.cve.org/CVERecord?id=CVE-2026-114146) | Crítica | No | MICROSOFT |
| [CVE-2026-80095](https://www.cve.org/CVERecord?id=CVE-2026-80095) | Crítica | No | MICROSOFT |
| [CVE-2026-95962](https://www.cve.org/CVERecord?id=CVE-2026-95962) | Crítica | No | MICROSOFT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-microsoft-de-noviembre-de-2026).
