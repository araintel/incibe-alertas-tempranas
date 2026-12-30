---
titulo: "Múltiples vulnerabilidades en productos de PaperCut"
slug: "multiples-vulnerabilidades-en-productos-de-papercut"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-30 00:00:00"
fecha_publicacion_iso: "2026-12-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Acceso no autorizado", "Actualización", "Aplicación", "Autenticación", "Código arbitrario", "Configuración", "Control de acceso", "Copia seguridad - backup", "Divulgación de información", "Escalada de privilegios", "Explotación", "Explotación de Vulnerabilidades de software", "Indicadores", "Java", "Linux", "Permisos", "RCE", "Remoto", "Software"]
cve: ["CVE-2026-160619", "CVE-2026-160620"]
territorio: "Internacional"
identificador: "INCIBE-2026-1070"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-papercut"
---


**INCIBE-CERT publicó el 30 de diciembre de 2026 el aviso INCIBE-2026-1070 de importancia crítica (5 sobre 5).**

## Recursos afectados

PaperCut NG y PaperCut MF en Windows, Linux y macOS:

Rama 26.x: hasta la versión 26.0.7, incluida.

Rama 25.x: hasta la versión 25.0.14, incluida.

Rama 24.x y anteriores: todas las versiones.

PaperCut Hive, PaperCut Pocket, Mobility Print y Print Deploy quedan fuera del alcance de este aviso.

## Descripción

Aharon Shuvax, Ismail Kamran (Echo Secure) y el equipo de amenazas de Anthropic, asistido por Claude, han informado sobre varios fallos en PaperCut NG y MF. El boletín recoge 7 vulnerabilidades, 2 de severidad crítica, 3 altas y 2 medias.

Su explotación podría permitir a un atacante ejecutar código en el servidor de aplicaciones, obtener privilegios de administrador, modificar la configuración de seguridad, acceder a información sensible, escribir archivos en ubicaciones no autorizadas o redirigir y cancelar trabajos de impresión retenidos.

PaperCut ha confirmado ataques contra servidores expuestos a Internet en los que se combinaron hasta 4 vulnerabilidades para ejecutar código de forma remota. El fabricante no ha identificado públicamente los fallos concretos que se explotaron en esos ataques.

## Solución

Bloquear el acceso entrante desde Internet, también a través de servidores proxy inversos. Priorizar las instalaciones que estén o hayan estado expuestas. Hasta completar la actualización, limitar el acceso interno a usuarios y equipos de confianza.

Antes de modificar el servidor, revisar los indicadores de compromiso y comprobar que se dispone de una copia de seguridad reciente. Si hay indicios de intrusión, activar el procedimiento de respuesta a incidentes y preservar las copias existentes. PaperCut recomienda reconstruir el servidor de aplicaciones y restaurar una copia limpia anterior a la actividad sospechosa.

Revisar la lista de comprobaciones previas y descargar la actualización de PaperCut correspondiente:

Rama 26.x: instalar la versión 26.0.8, incluso si ya se aplicó la actualización del 10 de diciembre.

Rama 25.x: instalar la versión 25.0.15 si se mantiene esta rama o migrar a la 26.0.8.

Rama 24.x y anteriores: comprobar los requisitos de migración y actualizar a la versión 26.0.8. No hay parches para estas ramas.

En Linux y macOS, PaperCut recomienda instalar la versión 26.0.8 o posterior. La 25.0.15 corrige los 7 fallos de este aviso, pero no incorpora las correcciones de Print Provider del boletín del 10 de diciembre.

Para aplicar y verificar la actualización:

Si las estaciones de liberación de trabajos (Release Stations) se ejecutan en equipos independientes, completar la configuración de seguridad de las estaciones para evitar que dejen de conectarse. Con las versiones 26.0.7 y 25.0.14, puede hacerse antes de actualizar. Con versiones anteriores, hacerlo inmediatamente después. Si ya se completó, no es necesario repetirla.

Actualizar conjuntamente el servidor de aplicaciones y todos los servidores de sitio. Actualizar también los servidores de impresión secundarios y mantener la misma rama en toda la instalación. Verificar la versión en el apartado About de la consola de administración.

Revisar todas las instalaciones, incluidas las internas y las ya actualizadas. Buscar cuentas o cambios de privilegios inesperados, complementos desconocidos en server/lib-ext/ y alteraciones del archivo server.log. Comprobar también si aparecen dispositivos no re…

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-160619](https://www.cve.org/CVERecord?id=CVE-2026-160619) | Crítica | No | PAPERCUT |
| [CVE-2026-160620](https://www.cve.org/CVERecord?id=CVE-2026-160620) | Crítica | No | PAPERCUT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-papercut).
