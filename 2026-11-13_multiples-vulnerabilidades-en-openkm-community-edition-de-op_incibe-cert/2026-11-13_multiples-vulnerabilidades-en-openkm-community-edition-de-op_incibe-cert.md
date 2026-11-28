---
titulo: "Múltiples vulnerabilidades en OpenKM Community Edition de OpenKM"
slug: "multiples-vulnerabilidades-en-openkm-community-edition-de-openkm"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-13 00:00:00"
fecha_publicacion_iso: "2026-11-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Código arbitrario", "Control de acceso", "Software", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-112181", "CVE-2026-112182"]
territorio: "Internacional"
identificador: "INCIBE-2026-895"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-openkm-community-edition-de-openkm"
---


**INCIBE-CERT publicó el 13 de noviembre de 2026 el aviso INCIBE-2026-895 de importancia alta (4 sobre 5).**

## Recursos afectados

OpenKM Community Edition, versiones 6.3.3 a 6.3.13 y 7.0.3; componentes FormUtils / LocalEntityResolver.

OpenKM Community Edition, versiones 6.3.12 y 6.3.13; gestión de definiciones de workflow. La rama 7.x no está afectada por esta vulnerabilidad, ya que no incluye el motor jBPM.

## Descripción

INCIBE ha coordinado la publicación de 2 vulnerabilidades de severidad alta que afectan a OpenKM...

## Solución

Actualizar OpenKM CE 7.0.3 a 7.0.4, ya publicada. Según el fabricante, se ha corregido el resolver de entidades y se han deshabilitado las entidades externas generales y de parámetros, activando FEATURE_SECURE_PROCESSING. Para las versiones 6.3.3 a 6.3.13, la corrección se incorporará en 6.3.14, pendiente de publicación; también se eliminan las peticiones HTTP para DTD no locales.

Actualizar a OpenKM CE 6.3.14 cuando esté disponible. El fabricante indica que el registro y borrado de definiciones de proceso requerirán el rol de administrador en la capa de negocio, cubriendo REST, SOAP y la interfaz de administración.

Como mitigación temporal del acceso al workflow, el fabricante propone bloquear en el proxy inverso o firewall el acceso de usuarios no administradores a /OpenKM/services/rest/workflow/* y /OpenKM/services/OKMWorkflow. Si no se utilizan los servicios web, bloquear /OpenKM/services/* completo.

El fabricante recomienda migrar a OpenKM CE 7.0.4. Antes de migrar desde 6.3.x, debe tenerse en cuenta que 7.x no incluye el motor de workflow jBPM.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-112181](https://www.cve.org/CVERecord?id=CVE-2026-112181) | Alta | No | OPENKM |
| [CVE-2026-112182](https://www.cve.org/CVERecord?id=CVE-2026-112182) | Alta | No | OPENKM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-openkm-community-edition-de-openkm).
