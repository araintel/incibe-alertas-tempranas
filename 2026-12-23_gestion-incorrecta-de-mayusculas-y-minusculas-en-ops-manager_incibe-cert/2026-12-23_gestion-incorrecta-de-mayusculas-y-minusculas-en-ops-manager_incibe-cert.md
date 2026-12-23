---
titulo: "Gestión incorrecta de mayúsculas y minúsculas en Ops Manager de MongoDB"
slug: "gestion-incorrecta-de-mayusculas-y-minusculas-en-ops-manager-de-mongodb"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-23 00:00:00"
fecha_publicacion_iso: "2026-12-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Confidencialidad", "Contraseña", "Control de acceso", "Datos", "Disponibilidad", "Gestión de identidades", "Integridad", "Permisos", "Remoto", "Software", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-155101"]
territorio: "Internacional"
identificador: "INCIBE-2026-1065"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/gestion-incorrecta-de-mayusculas-y-minusculas-en-ops-manager-de-mongodb"
---


**INCIBE-CERT publicó el 23 de diciembre de 2026 el aviso INCIBE-2026-1065 de importancia crítica (5 sobre 5).**

## Recursos afectados

MongoDB Ops Manager con registro libre de usuarios, habilitado de forma predeterminada:

Rama 8.0: versiones de la 8.0.0 a la 8.0.29, ambas incluidas.

Rama 9.0: versiones de la 9.0.0 a la 9.0.3, ambas incluidas.

## Descripción

MongoDB ha publicado 1 vulnerabilidad de severidad crítica en el restablecimiento de contraseñas de Ops Manager. Si el registro libre de usuarios está habilitado, un atacante remoto sin autenticar podría cambiar la contraseña de otra cuenta local, incluida la del administrador global. Esto podría impedir el acceso del usuario legítimo y permitir al atacante controlar la instalación y consultar o modificar datos de todas las organizaciones y proyectos.

## Solución

Como medida provisional, restringir el registro de usuarios a quienes reciban una invitación. En la configuración de Ops Manager, activar Invitation Only Mode (parámetro mms.user.invitationOnly con valor true). Comprobar que los nuevos usuarios ya no puedan registrarse por su cuenta.

Consultar el portal de descargas de Ops Manager e instalar una versión que MongoDB identifique como corregida en cuanto esté disponible. Revisar los restablecimientos de contraseña y los cambios de permisos recientes, en especial los de las cuentas con el rol Global Owner.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-155101](https://www.cve.org/CVERecord?id=CVE-2026-155101) | Crítica | No | MONGODB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/gestion-incorrecta-de-mayusculas-y-minusculas-en-ops-manager-de-mongodb).
