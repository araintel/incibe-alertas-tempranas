---
titulo: "Múltiples vulnerabilidades en productos de Mitel"
slug: "multiples-vulnerabilidades-en-productos-de-mitel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Comunicaciones y redes", "Divulgación de información", "Inyección", "Microsoft", "RCE", "Software", "Telefonía", "Vulnerabilidad", "Web", "Windows"]
cve: ["CVE-2026-105519", "CVE-2026-142748", "CVE-2026-145705"]
territorio: "Internacional"
identificador: "INCIBE-2026-1052"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel-1"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1052 de importancia crítica (5 sobre 5).**

## Recursos afectados

Mitel considera afectados por [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705) y [CVE-2026-105519](https://www.cve.org/CVERecord?id=CVE-2026-105519) todos los sistemas Windows y Windows Server que alojan productos de Mitel. Los productos basados en Linux quedan excluidos.

Para [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) (NemesIIS), el fabricante confirma la afectación de los siguientes productos instalados en Windows Server.

MiVoice Connect R20.0 SP2 y anteriores.

Mitel Collaboration Management (CMG) 9.x, Mitel InAttend 9.x y Mitel Virtual Reception desde 8.0 hasta 9.4 SP1, ambas incluidas.

OpenScape SESAP V2 R1.1.10 y anteriores.

MiContact Center Business 10.x y anteriores, Mitel CX 3.x y anteriores y MiContact Center Enterprise 9.x.

Continúa la evaluación de MiCollab Advanced Messaging, Mitel Revolution, OpenScape Voice Trace Manager, Mitel CX Continuity, MiContact Center High Availability, MiContact Center Outbound, Mitel Interaction Recording y Mitel Workforce Management.

## Descripción

Mitel ha publicado información sobre 3 vulnerabilidades de componentes de Microsoft utilizados en sus productos, 1 de severidad crítica y 2 altas. Un atacante remoto sin autenticar podría ejecutar código en el servidor, eludir las restricciones de acceso a una aplicación o consultar información confidencial. El impacto depende de los servicios instalados y de la configuración de Windows.

## Solución

Instalar cuanto antes las actualizaciones de seguridad de Microsoft aplicables a Windows, Windows Server, IIS y .NET Framework. Para NemesIIS, seguir las instrucciones específicas de Mitel para cada producto.

MiVoice Connect. Consultar KB000007883.

CMG, InAttend y Virtual Reception. Consultar KB000129585.

OpenScape SESAP y MiContact Center Enterprise. Consultar KB000129612.

MiContact Center Business. Consultar KB000129578.

Mitel CX. Consultar KB000129581.

Si no se tiene acceso a los artículos, solicitar las instrucciones al distribuidor autorizado. Revisar el boletín de Mitel para comprobar los cambios de estado de los productos en evaluación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | Mitel |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel-1).
