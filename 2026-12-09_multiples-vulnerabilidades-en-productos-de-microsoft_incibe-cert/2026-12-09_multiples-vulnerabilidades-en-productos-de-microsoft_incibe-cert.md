---
titulo: "[Actualización 14/12/2026] Boletín de seguridad de Microsoft de diciembre de 2026"
slug: "actualizacion-14-12-2026-boletin-de-seguridad-de-microsoft-de-diciembre-de-2026"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-14 00:00:00"
fecha_publicacion_iso: "2026-12-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Correo electrónico", "Escalada de privilegios", "Explotación", "Microsoft", "RCE", "Suplantación", "Vulnerabilidad", "Windows", "XSS"]
cve: ["CVE-2026-109470", "CVE-2026-118158", "CVE-2026-118743", "CVE-2026-122851", "CVE-2026-125570", "CVE-2026-128173", "CVE-2026-130095", "CVE-2026-130098", "CVE-2026-130134", "CVE-2026-130196", "CVE-2026-131664", "CVE-2026-132566", "CVE-2026-132573", "CVE-2026-132575", "CVE-2026-133300", "CVE-2026-135332", "CVE-2026-135352", "CVE-2026-135353", "CVE-2026-136558", "CVE-2026-136561", "CVE-2026-136562", "CVE-2026-139934", "CVE-2026-141666", "CVE-2026-142748", "CVE-2026-144371", "CVE-2026-145693", "CVE-2026-145700", "CVE-2026-42897", "CVE-2026-44816", "CVE-2026-45493", "CVE-2026-96240"]
territorio: "Internacional"
identificador: "INCIBE-2026-992"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-microsoft-0"
---


**INCIBE-CERT publicó el 14 de diciembre de 2026 el aviso INCIBE-2026-992 de importancia crítica (5 sobre 5).**

## Recursos afectados

Azure API Management Classic en los niveles Developer, Basic, Standard y Premium. Los niveles v2 y Consumption quedan fuera del alcance de [CVE-2026-139934](https://www.cve.org/CVERecord?id=CVE-2026-139934).

Exchange Server Subscription Edition con Outlook en la web y las versiones de Exchange Server y Exchange Online que figuran en las fichas correspondientes.

Aplicaciones ASP.NET que permiten la compilación dinámica en .NET Framework 3.5, 4.6.2, 4.7, 4.7.1, 4.7.2, 4.8 y 4.8.1.

Entre otros, Windows, Hyper-V, Kerberos, DNS, OLE, QUIC, OpenSSH para Windows, el cliente de Escritorio remoto, Office, Visio, SharePoint, Intune, Defender, Copilot, Identity Manager, Azure Center for SAP Solutions y Azure Kubernetes Service. Consultar las ediciones y compilaciones en la guía de actualizaciones de Microsoft.

## Descripción

Microsoft ha publicado 1.329 vulnerabilidades propias en su boletín de diciembre, 30 de severidad crítica, 854 altas, 427 medias y 18 bajas según su puntuación CVSS. Un atacante podría ejecutar código, elevar privilegios, acceder a secretos o suplantar a otros usuarios.

Se ha confirmado la explotación activa de [CVE-2026-139934](https://www.cve.org/CVERecord?id=CVE-2026-139934) en Azure API Management y [CVE-2026-145693](https://www.cve.org/CVERecord?id=CVE-2026-145693) en Exchange Server.

## Solución

En Azure API Management Classic, revisar en Azure Service Health la notificación MZK9-GH0 del 24 de noviembre. Microsoft corrigió el servicio el 19 de noviembre. En instancias expuestas, cambiar los secretos y credenciales de APIM y los secretos referenciados de Key Vault. Investigar accesos anómalos. No hace falta repetir la rotación realizada tras la notificación.

En Exchange Server Subscription Edition actualizado a junio de 2026 o posterior, comprobar con Exchange Health Checker la aplicación de la mitigación de emergencia. Si el servicio automático no está disponible, seguir la guía de Exchange para aplicar EOMT con el identificador [CVE-2026-42897](https://www.cve.org/CVERecord?id=CVE-2026-42897). Es la misma mitigación, por lo que, si continúa activa, no hay que repetirla. Es temporal y no protege en Internet Explorer ni en el modo IE de Edge.

En servidores ASP.NET, aplicar la actualización acumulativa de .NET Framework del 8 de diciembre o la versión corregida de la aplicación de terceros y reiniciar los servidores. Como protección complementaria, aplicar la regla de Azure WAF correspondiente al servicio y versión.

Para cada producto restante, seleccionar la versión en la guía de Microsoft, aplicar la actualización o la medida indicada y verificar la compilación resultante. En servicios gestionados, comprobar si la ficha requiere alguna actuación del cliente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-139934](https://www.cve.org/CVERecord?id=CVE-2026-139934) | Crítica | Sí | MICROSOFT |
| [CVE-2026-145693](https://www.cve.org/CVERecord?id=CVE-2026-145693) | Crítica | Sí | MICROSOFT |
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | Sí | MICROSOFT |
| [CVE-2026-109470](https://www.cve.org/CVERecord?id=CVE-2026-109470) | Crítica | No | MICROSOFT |
| [CVE-2026-118158](https://www.cve.org/CVERecord?id=CVE-2026-118158) | Crítica | No | MICROSOFT |
| [CVE-2026-132575](https://www.cve.org/CVERecord?id=CVE-2026-132575) | Crítica | No | MICROSOFT |
| [CVE-2026-118743](https://www.cve.org/CVERecord?id=CVE-2026-118743) | Crítica | No | MICROSOFT |
| [CVE-2026-122851](https://www.cve.org/CVERecord?id=CVE-2026-122851) | Crítica | No | MICROSOFT |
| [CVE-2026-125570](https://www.cve.org/CVERecord?id=CVE-2026-125570) | Crítica | No | MICROSOFT |
| [CVE-2026-128173](https://www.cve.org/CVERecord?id=CVE-2026-128173) | Crítica | No | MICROSOFT |
| [CVE-2026-131664](https://www.cve.org/CVERecord?id=CVE-2026-131664) | Crítica | No | MICROSOFT |
| [CVE-2026-130095](https://www.cve.org/CVERecord?id=CVE-2026-130095) | Crítica | No | MICROSOFT |
| [CVE-2026-130098](https://www.cve.org/CVERecord?id=CVE-2026-130098) | Crítica | No | MICROSOFT |
| [CVE-2026-130134](https://www.cve.org/CVERecord?id=CVE-2026-130134) | Crítica | No | MICROSOFT |
| [CVE-2026-130196](https://www.cve.org/CVERecord?id=CVE-2026-130196) | Crítica | No | MICROSOFT |
| [CVE-2026-132566](https://www.cve.org/CVERecord?id=CVE-2026-132566) | Crítica | No | MICROSOFT |
| [CVE-2026-132573](https://www.cve.org/CVERecord?id=CVE-2026-132573) | Crítica | No | MICROSOFT |
| [CVE-2026-133300](https://www.cve.org/CVERecord?id=CVE-2026-133300) | Crítica | No | MICROSOFT |
| [CVE-2026-135332](https://www.cve.org/CVERecord?id=CVE-2026-135332) | Crítica | No | MICROSOFT |
| [CVE-2026-135352](https://www.cve.org/CVERecord?id=CVE-2026-135352) | Crítica | No | MICROSOFT |
| [CVE-2026-135353](https://www.cve.org/CVERecord?id=CVE-2026-135353) | Crítica | No | MICROSOFT |
| [CVE-2026-136558](https://www.cve.org/CVERecord?id=CVE-2026-136558) | Crítica | No | MICROSOFT |
| [CVE-2026-136561](https://www.cve.org/CVERecord?id=CVE-2026-136561) | Crítica | No | MICROSOFT |
| [CVE-2026-136562](https://www.cve.org/CVERecord?id=CVE-2026-136562) | Crítica | No | MICROSOFT |
| [CVE-2026-141666](https://www.cve.org/CVERecord?id=CVE-2026-141666) | Crítica | No | MICROSOFT |
| [CVE-2026-144371](https://www.cve.org/CVERecord?id=CVE-2026-144371) | Crítica | No | MICROSOFT |
| [CVE-2026-145700](https://www.cve.org/CVERecord?id=CVE-2026-145700) | Crítica | No | MICROSOFT |
| [CVE-2026-44816](https://www.cve.org/CVERecord?id=CVE-2026-44816) | Crítica | No | MICROSOFT |
| [CVE-2026-45493](https://www.cve.org/CVERecord?id=CVE-2026-45493) | Crítica | No | MICROSOFT |
| [CVE-2026-96240](https://www.cve.org/CVERecord?id=CVE-2026-96240) | Crítica | No | MICROSOFT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-microsoft-0).
