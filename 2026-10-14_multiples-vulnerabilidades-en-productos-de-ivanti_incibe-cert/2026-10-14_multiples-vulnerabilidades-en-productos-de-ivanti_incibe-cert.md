---
titulo: "Múltiples vulnerabilidades en productos de Ivanti"
slug: "multiples-vulnerabilidades-en-productos-de-ivanti"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Acceso no autorizado", "Actualización", "Código arbitrario", "Divulgación de información", "Explotación", "Path Traversal", "RCE", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-104935", "CVE-2026-106042", "CVE-2026-109412", "CVE-2026-111357", "CVE-2026-118527"]
territorio: "Internacional"
identificador: "INCIBE-2026-737"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-4"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-737 de importancia alta (4 sobre 5).**

## Recursos afectados

[Actualización 03/11/2026]

La ampliación del aviso de Connect Secure afecta a:

La rama 25.1.1 anterior a 25.1.1.3.

La rama 22.8 anterior a 22.8R2.6.

Se conserva la afectación ya publicada de la rama 25.1.2 por [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935) y su migración a una versión corregida de 25.1.3.

Ivanti Xtraction, versiones 2026.2.1 y anteriores.

Ivanti Neurons Patch for Intune, entornos en la nube anteriores a la actualización automática aplicada el 16 de septiembre de 2026.

Las versiones 22.7R2.14 y anteriores de Ivanti Connect Secure no están afectadas por [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935).

## Descripción

Ivanti ha publicado 7 vulnerabilidades: 2 de severidad crítica, 3 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir la ejecución de comandos arbitrarios, la obtención de credenciales, el acceso a archivos, la modificación de directorios o sitios de confianza y la divulgación de información sensible.

Ivanti ha confirmado la explotación activa y limitada de [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935), que afecta a Ivanti Connect Secure. El fabricante no tiene constancia de que las vulnerabilidades de Xtraction o Neurons Patch para Intune estén siendo explotadas.

[Actualización 03/11/2026]

Volexity ha identificado una cadena de explotación en Ivanti Connect Secure que permite obtener ejecución de código con privilegios de root sin autenticación. A [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935) se añaden [CVE-2026-111357](https://www.cve.org/CVERecord?id=CVE-2026-111357) y [CVE-2026-118527](https://www.cve.org/CVERecord?id=CVE-2026-118527); las 3 presentan explotación conocida.

El aviso agrupa ahora 9 vulnerabilidades: 2 críticas, 4 altas y 3 medias. No se ha confirmado explotación de las vulnerabilidades de Xtraction o Neurons Patch for Intune.

## Solución

Aplicar las siguientes actualizaciones:

[Actualización 03/11/2026]

Connect Secure:

Rama 25.1.1: 25.1.1.3.

Rama 22.8: 22.8R2.6; se recomienda migrar a la rama 25.1 compatible.

Instalaciones de 25.1.2 afectadas por [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935): migrar a 25.1.3.1 o una versión posterior corregida y compatible.

Las versiones 25.1.1.2 y 22.8R2.5 no corrigen las 2 vulnerabilidades añadidas. Un resultado limpio de Integrity Checker Tool no descarta esta cadena: la actividad observada modifica memoria y restaura después la configuración. Ante sospechas, preservar las evidencias e investigar el dispositivo.

Ivanti Xtraction 2026.2.1 y anteriores: actualizar a la versión 2026.4.

La corrección para Ivanti Neurons Patch for Intune fue aplicada automáticamente en todos los entornos en la nube el 16 de septiembre de 2026. Como medida preventiva, Ivanti recomienda rotar el secreto de cliente asociado al registro de la aplicación de Microsoft Entra ID utilizado por Patch for Intune Application Publisher.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-106042](https://www.cve.org/CVERecord?id=CVE-2026-106042) | Crítica | No | IVANTI |
| [CVE-2026-109412](https://www.cve.org/CVERecord?id=CVE-2026-109412) | Crítica | No | IVANTI |
| [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935) | Alta | Si | IVANTI |
| [CVE-2026-111357](https://www.cve.org/CVERecord?id=CVE-2026-111357) | Alta | Si | IVANTI |
| [CVE-2026-118527](https://www.cve.org/CVERecord?id=CVE-2026-118527) | Media | Si | IVANTI |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-4).
