---
titulo: "Uso de credenciales débiles en supervisores boss de CAREL"
slug: "uso-de-credenciales-debiles-en-supervisores-boss-de-carel"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-23 00:00:00"
fecha_publicacion_iso: "2026-12-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Configuración", "Contraseña", "Control de acceso", "Cortafuego", "Explotación", "Industria", "Integridad", "Remoto", "Sistemas de control industrial", "VPN", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-149358"]
territorio: "Internacional"
identificador: "INCIBE-2026-1064"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-debiles-en-supervisores-boss-de-carel"
---


**INCIBE-CERT publicó el 23 de diciembre de 2026 el aviso INCIBE-2026-1064 de importancia crítica (5 sobre 5).**

## Recursos afectados

Supervisores CAREL de la rama 1.x:

boss, boss one y boss micro: versiones anteriores a Service Pack 1.15.0.

boss mini: versiones anteriores a Service Pack 1.15.0 hotfix 20260501.

La rama 2.x no está afectada.

## Descripción

CAREL ha publicado, en coordinación con CSIRT Italia, 1 vulnerabilidad de severidad crítica en los supervisores de la familia boss y ha confirmado su explotación. Un atacante remoto sin autenticar con acceso a la interfaz web podría obtener permisos de administrador, consultar datos y alterar las consignas, los horarios y las alarmas. Estos cambios podrían interrumpir la supervisión de instalaciones de refrigeración y climatización.

## Solución

Comprobar el modelo y la versión en la interfaz web. En boss mini, verificar también el identificador del hotfix. Conservar los registros antes de actualizar siempre que sea posible, sin retrasar la instalación.

Descargar del portal KSA de CAREL la actualización correspondiente y verificar la versión instalada:

boss, boss one y boss micro: instalar Service Pack 1.15.0 o posterior.

boss mini: instalar Service Pack 1.15.0 hotfix 20260501 o posterior.

Retirar la interfaz de administración de Internet. Permitir el acceso remoto únicamente mediante VPN y limitar el puerto TCP 8443 a direcciones autorizadas mediante un cortafuegos externo. Mantener activo el cortafuegos integrado y separar el supervisor de las redes de oficina e invitados.

Revisar antes y después de actualizar los accesos privilegiados desde direcciones desconocidas, los cambios de configuración y las aplicaciones inesperadas. Seguir la sección 5 de las partes A y B de la guía de seguridad de CAREL 2.2. La ausencia de anomalías en los registros no descarta una intrusión.

Si se observan indicios de compromiso, preservar las evidencias, restringir el acceso de red en coordinación con los responsables de la instalación y contactar con psirt@carel.com. Con apoyo técnico, desconectar el acceso remoto, exportar la configuración y los registros de diagnóstico y realizar una copia de seguridad completa antes de restablecer el equipo de fábrica. Reconfigurar las cuentas, cambiar todas las contraseñas y aplicar la actualización correspondiente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-149358](https://www.cve.org/CVERecord?id=CVE-2026-149358) | Crítica | Sí | CAREL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-debiles-en-supervisores-boss-de-carel).
