---
titulo: "Omisión del control de acceso en Drupal"
slug: "omision-del-control-de-acceso-en-drupal"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Control de acceso", "Explotación", "Remoto", "Vulnerabilidad"]
cve: ["CVE-2026-136716"]
territorio: "Internacional"
identificador: "INCIBE-2026-953"
importancia: ""
importancia_nivel: 0
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-del-control-de-acceso-en-drupal"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-953.**

## Recursos afectados

Drupal en versiones anteriores a 10.6.23.

Drupal desde 11.0.0 hasta antes de 11.3.23.

Drupal 11.4.x en versiones anteriores a 11.4.14.

La exposición depende de que el instalador sea accesible de forma remota y del estado de la instalación. Según Drupal, los sitios que ya habían protegido el instalador frente al acceso remoto están protegidos frente a este fallo. La interfaz de administración no indica si el sitio se encuentra en el estado vulnerable.

## Descripción

Andrew Berry, Tim Hestenes Lehnen, Dave Long, James Sherwin y Cathy Theys han informado sobre 1 vulnerabilidad en el instalador de Drupal. Un atacante sin autenticar podría tomar el control de un sitio con el instalador accesible de forma remota si la instalación se encuentra en determinados estados incompletos o inusuales. Drupal confirma que la vulnerabilidad se está explotando.

## Solución

Actualizar a Drupal 10.6.23, 11.3.23 o 11.4.14, según la rama instalada. Si se utiliza una rama sin soporte de seguridad, migrar a una rama mantenida.

Ejecutar update.php después de instalar la actualización. Este paso aplica la corrección a los sitios de producción que se encuentren en el estado vulnerable.

Bloquear el acceso remoto al instalador en los sitios nuevos y existentes siguiendo la guía para proteger el instalador.

Si el instalador estuvo expuesto, revisar los registros y buscar cambios imprevistos realizados por la cuenta de usuario 1 o sobre ella. Comprobar que su correo pertenece a la organización y valorar el cambio de contraseña. Ante indicios de intrusión, seguir la guía de respuesta de Drupal.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-136716](https://www.cve.org/CVERecord?id=CVE-2026-136716) | Crítica | Sí | Drupal |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-del-control-de-acceso-en-drupal).
