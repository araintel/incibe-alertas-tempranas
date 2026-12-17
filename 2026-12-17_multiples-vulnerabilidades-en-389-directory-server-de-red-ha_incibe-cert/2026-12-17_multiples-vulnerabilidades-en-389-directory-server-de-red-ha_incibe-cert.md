---
titulo: "Múltiples vulnerabilidades en 389 Directory Server de Red Hat"
slug: "multiples-vulnerabilidades-en-389-directory-server-de-red-hat"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Certificado", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Gestión de identidades", "Integridad", "Linux", "Permisos", "Red Hat", "Software", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-137554"]
territorio: "Internacional"
identificador: "INCIBE-2026-1040"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-389-directory-server-de-red-hat"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1040 de importancia crítica (5 sobre 5).**

## Recursos afectados

Instalaciones de 389 Directory Server con el paquete 389-ds-base sin corregir en los siguientes canales de Red Hat Enterprise Linux (RHEL).

RHEL 10, rama 3.3.0 del paquete, compilaciones anteriores a 3.3.0-7.el10_3.

RHEL 10.2 con soporte ampliado, rama 3.2.0 del paquete, compilaciones anteriores a 3.2.0-15.el10_2.

Los boletines incluyen paquetes para las arquitecturas x86_64, aarch64, ppc64le y s390x, así como los paquetes correspondientes de Red Hat CodeReady Linux Builder. La función afectada por el fallo crítico se incorporó en 389-ds-base 3.2.0.

## Descripción

Dave Aitel, de OpenAI, y los equipos de Ada Logics y Anthropic han informado sobre 2 vulnerabilidades en 389 Directory Server, 1 de severidad crítica y 1 alta. Un atacante remoto sin autenticar podría modificar los certificados de confianza y los permisos del servidor o provocar una denegación de servicio. En instalaciones que vinculan certificados con identidades, también podría suplantar a un usuario.

## Solución

Aplicar la actualización de 389-ds-base correspondiente al canal de mantenimiento del sistema y comprobar que la versión instalada incluye la corrección.

RHEL 10. Instalar 3.3.0-7.el10_3 o una compilación posterior del mismo canal, según RHSA-2026:116552.

RHEL 10.2 con soporte ampliado. Instalar 3.2.0-15.el10_2 o una compilación posterior del mismo canal, según RHSA-2026:116551.

Hasta aplicar el parche, limitar el acceso de red al servicio LDAP y a las conexiones con StartTLS a los equipos de confianza. Esta medida reduce la exposición. Deshabilitar el acceso anónimo resulta insuficiente porque el fallo también afecta a operaciones de usuarios autenticados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-137554](https://www.cve.org/CVERecord?id=CVE-2026-137554) | Crítica | No | RED HAT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-389-directory-server-de-red-hat).
