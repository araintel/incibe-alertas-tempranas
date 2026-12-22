---
titulo: "Invalidación incorrecta de sesión en Nexus Repository 3 de Sonatype"
slug: "invalidacion-incorrecta-de-sesion-en-nexus-repository-3-de-sonatype"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-22 00:00:00"
fecha_publicacion_iso: "2026-12-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Confidencialidad", "Control de acceso", "DevOps - DevSecOps", "Gestión de identidades", "Integridad", "Permisos", "Remoto", "Software", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-154392"]
territorio: "Internacional"
identificador: "INCIBE-2026-1060"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/invalidacion-incorrecta-de-sesion-en-nexus-repository-3-de-sonatype"
---


**INCIBE-CERT publicó el 22 de diciembre de 2026 el aviso INCIBE-2026-1060 de importancia crítica (5 sobre 5).**

## Recursos afectados

Nexus Repository 3 Community Edition (CE) y Pro: versiones desde la 3.0.0 hasta la 3.98.x, ambas incluidas.

Para que el fallo sea explotable, debe estar habilitada la autenticación mediante tokens de portador para el formato de paquete afectado. La vulnerabilidad afecta a las cuentas locales. El usuario anónimo no dispone de estos tokens.

## Descripción

Jiawei Guo ha informado sobre 1 vulnerabilidad de severidad crítica en Nexus Repository 3 de Sonatype. Si se crea una cuenta con el mismo identificador que otra eliminada, un atacante que conserve un token de la cuenta anterior podría acceder con los permisos de la nueva. En función de esos permisos, podría consultar o modificar el contenido del repositorio e incluso publicar paquetes.

## Solución

Actualizar Nexus Repository 3 CE o Pro a la versión 3.99.0 o posterior.

Tras instalar el parche, aún podrían quedar almacenados tokens de cuentas eliminadas antes de la actualización. Sonatype recomienda adoptar las siguientes medidas:

No reutilizar el identificador de una cuenta eliminada hasta comprobar que no quedan tokens asociados. En caso de duda, asignar un identificador nuevo y único.

Identificar las cuentas que se hayan vuelto a crear con el mismo identificador y revisar el contenido de los repositorios al que tenían acceso.

Si no es posible actualizar de inmediato, utilizar siempre identificadores nuevos y desactivar los mecanismos de autenticación mediante tokens de portador que no sean necesarios en Administration > Security > Realms.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-154392](https://www.cve.org/CVERecord?id=CVE-2026-154392) | Crítica | No | SONATYPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/invalidacion-incorrecta-de-sesion-en-nexus-repository-3-de-sonatype).
