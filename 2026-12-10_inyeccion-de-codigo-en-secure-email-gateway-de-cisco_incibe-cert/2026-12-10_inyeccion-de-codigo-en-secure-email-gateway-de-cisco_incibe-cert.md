---
titulo: "Inyección de código en Secure Email Gateway de Cisco"
slug: "inyeccion-de-codigo-en-secure-email-gateway-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-10 00:00:00"
fecha_publicacion_iso: "2026-12-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "Código arbitrario", "Correo electrónico", "Escalada de privilegios", "Explotación", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-131530"]
territorio: "Internacional"
identificador: "INCIBE-2026-1004"
importancia: "Media"
importancia_nivel: 3
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-secure-email-gateway-de-cisco"
---


**INCIBE-CERT publicó el 10 de diciembre de 2026 el aviso INCIBE-2026-1004 de importancia media (3 sobre 5).**

## Recursos afectados

Cisco Secure Email Gateway, tanto en equipos físicos como en máquinas virtuales, con una versión del motor Anti-Spam anterior a 3.13.3-118, independientemente de la configuración.

## Descripción

Cisco ha publicado 1 vulnerabilidad de severidad media en el motor Anti-Spam de AsyncOS para Secure Email Gateway. Un atacante remoto sin autenticar podría enviar un correo manipulado y encadenar varias debilidades para ejecutar comandos con privilegios de root en el sistema operativo del dispositivo.

Cisco ha confirmado la explotación activa de esta vulnerabilidad. Aunque su puntuación CVSS v3.1 es de 6,5, el fabricante califica el impacto de la cadena de ataque como crítico.

## Solución

Cisco recomienda comprobar los indicios de compromiso en cada equipo, incluidos todos los miembros del clúster. Revisar la salida de grep "System Security" system_logs y contrastarla con los registros externos de red y del cortafuego. La ausencia de indicios locales no descarta un ataque.

Si se sospecha que el equipo está comprometido

Conservar las evidencias antes de actualizar o reiniciar. En equipos físicos, contactar con el centro de asistencia técnica de Cisco (TAC).

En equipos virtuales, desplegar una nueva máquina, actualizar el motor, reconstruir la configuración y renovar las credenciales, claves y certificados. Si un miembro del clúster se ha visto comprometido, restablecer la seguridad de todos los miembros.

Si el análisis no ha podido completarse, contactar con el TAC de Cisco.

Actualización del motor Anti-Spam

Instalar la versión 3.13.3-118 o posterior. Si las actualizaciones automáticas están activadas, verificar que se haya aplicado la corrección. En caso contrario, utilizar el comando correspondiente y comprobar la versión resultante.

IronPort Anti-Spam. Ejecutar antispamupdate ironport force y comprobar la versión con antispamstatus ironport.

Cisco Intelligent Multi-Scan. Ejecutar antispamupdate multiscan force y comprobar la versión con antispamstatus multiscan.

Esta actualización no requiere actualizar AsyncOS ni reiniciar el equipo. Cisco no ha publicado una solución alternativa.

Cisco ya ha actualizado Secure Email Cloud Gateway. Los clientes de este servicio que hayan recibido una notificación de posible compromiso deben seguir las indicaciones de recuperación de Cisco, renovar credenciales y material criptográfico y restringir el acceso.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-131530](https://www.cve.org/CVERecord?id=CVE-2026-131530) | Media | Sí | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-secure-email-gateway-de-cisco).
