---
titulo: "Múltiples vulnerabilidades en Samba"
slug: "multiples-vulnerabilidades-en-samba"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Contraseña", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Escalada de privilegios", "RCE", "Remoto", "Samba", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-125632", "CVE-2026-135113"]
territorio: "Internacional"
identificador: "INCIBE-2026-1048"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-samba"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1048 de importancia crítica (5 sobre 5).**

## Recursos afectados

Samba 4.25.x anterior a 4.25.4, 4.24.x anterior a 4.24.11 y 4.23.x anterior a 4.23.15. Las ramas antiguas también pueden estar afectadas. El alcance de los fallos críticos depende del servicio habilitado.

Servicio RPC svcctl desde Samba 3.4.0, en versiones sin corregir.

Servidor LDAP de los controladores de dominio de Active Directory desde Samba 4.0.0, en versiones sin corregir.

## Descripción

Milad Nasr y James Burton, entre otros investigadores, han informado sobre fallos de seguridad en Samba. El proyecto ha corregido 15 vulnerabilidades, 2 de severidad crítica, 11 altas y 2 medias. Un atacante remoto sin autenticar podría obtener credenciales y claves de sesión de la memoria del servidor, interrumpir el servicio LDAP o llegar a ejecutar código con privilegios de root. Otros fallos permitirían a un usuario con permisos limitados tomar el control del dominio.

## Solución

Instalar la versión corregida de la rama correspondiente desde el sitio oficial de Samba o aplicar los paquetes de seguridad equivalentes de la distribución.

Samba 4.25.x. Actualizar a 4.25.4.

Samba 4.24.x. Actualizar a 4.24.11.

Samba 4.23.x. Actualizar a 4.23.15.

Para ramas sin soporte, migrar a una versión corregida y con mantenimiento. Si se utiliza la biblioteca talloc externa, comprobar que incorpora la corrección de la versión 2.6.0.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-125632](https://www.cve.org/CVERecord?id=CVE-2026-125632) | Crítica | No | SAMBA |
| [CVE-2026-135113](https://www.cve.org/CVERecord?id=CVE-2026-135113) | Crítica | No | SAMBA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-samba).
