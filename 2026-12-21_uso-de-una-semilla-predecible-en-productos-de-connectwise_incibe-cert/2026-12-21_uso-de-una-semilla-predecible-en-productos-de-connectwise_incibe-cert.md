---
titulo: "Uso de una semilla predecible en productos de ConnectWise"
slug: "uso-de-una-semilla-predecible-en-productos-de-connectwise"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-21 00:00:00"
fecha_publicacion_iso: "2026-12-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Copia seguridad - backup", "Linux", "RCE", "Remoto", "Software", "Suplantación", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-155756"]
territorio: "Internacional"
identificador: "INCIBE-2026-1058"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-una-semilla-predecible-en-productos-de-connectwise"
---


**INCIBE-CERT publicó el 21 de diciembre de 2026 el aviso INCIBE-2026-1058 de importancia crítica (5 sobre 5).**

## Recursos afectados

Agentes de R1Soft Server Backup Manager y Continuity Backup:

Linux Server Backup Agent: versiones anteriores a la 6.18.8.275.

Windows Server Backup Agent: versiones anteriores a la 6.18.8.274.

## Descripción

ConnectWise ha publicado 1 vulnerabilidad de severidad crítica en la autenticación de los agentes de R1Soft Server Backup y Continuity Backup. Un atacante remoto sin autenticar podría suplantar al gestor de copias de seguridad de confianza y ejecutar comandos con los privilegios del agente en el servidor protegido.

## Solución

ConnectWise recomienda aplicar las correcciones con prioridad alta. Si los agentes están expuestos a Internet, restringir las conexiones entrantes al puerto TCP 1167 para que solo puedan acceder las redes de administración de confianza.

R1Soft Server Backup Manager:

Actualizar primero el gestor a la versión 6.18.8.275. A continuación, actualizar el agente de cada servidor protegido según su sistema operativo:

Linux: instalar la versión 6.18.8.275 o posterior.

Windows: instalar la versión 6.18.8.274 o posterior.

Continuity Backup:

ConnectWise desplegará automáticamente la actualización de los agentes. Comprobar que los equipos protegidos disponen de la versión corregida para su sistema operativo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-155756](https://www.cve.org/CVERecord?id=CVE-2026-155756) | Crítica | No | CONNECTWISE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-una-semilla-predecible-en-productos-de-connectwise).
