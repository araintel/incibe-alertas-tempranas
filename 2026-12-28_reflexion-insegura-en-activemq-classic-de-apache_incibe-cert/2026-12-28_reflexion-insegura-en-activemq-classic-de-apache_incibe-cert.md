---
titulo: "Reflexión insegura en ActiveMQ Classic de Apache"
slug: "reflexion-insegura-en-activemq-classic-de-apache"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-28 00:00:00"
fecha_publicacion_iso: "2026-12-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Apache", "Autenticación", "Código arbitrario", "Comunicaciones y redes", "Conexiones", "Configuración", "Control de acceso", "Java", "Librerías de Software", "RCE", "Remoto", "Software", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-149118"]
territorio: "Internacional"
identificador: "INCIBE-2026-1068"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/reflexion-insegura-en-activemq-classic-de-apache"
---


**INCIBE-CERT publicó el 28 de diciembre de 2026 el aviso INCIBE-2026-1068 de importancia crítica (5 sobre 5).**

## Recursos afectados

Apache ActiveMQ Classic, incluidos los componentes ActiveMQ HTTP, ActiveMQ OSGi y ActiveMQ All:

Rama 5.x: desde la versión 5.14.0, incluida, hasta la 5.19.13, excluida.

Rama 6.x: desde la versión 6.0.0, incluida, hasta la 6.4.1, excluida.

El transporte WebSocket está deshabilitado de forma predeterminada. Solo están expuestas las instalaciones en las que un atacante pueda acceder a un conector WS o WSS activo.

## Descripción

Kimheng Lim (scarface) ha informado sobre 1 vulnerabilidad de severidad crítica en Apache ActiveMQ Classic. Un atacante remoto sin autenticar podría ejecutar código arbitrario con los permisos del proceso de mensajería si tiene acceso a un conector WebSocket (WS o WSS) habilitado.

## Solución

Apache recomienda actualizar ActiveMQ Classic a la versión corregida de cada rama:

Rama 5.x: actualizar a la versión 5.19.13.

Rama 6.x: actualizar a la versión 6.4.1.

Priorizar los servidores con conectores WS o WSS accesibles desde redes no confiables. Hasta completar la actualización, deshabilitar los conectores que no se utilicen y permitir que solo los clientes autorizados se conecten a los que deban seguir activos. Comprobar la versión en ejecución en cada servidor tras la actualización.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-149118](https://www.cve.org/CVERecord?id=CVE-2026-149118) | Crítica | No | APACHE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/reflexion-insegura-en-activemq-classic-de-apache).
