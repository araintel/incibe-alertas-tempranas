---
titulo: "Múltiples vulnerabilidades en el paquete PHP de Synology"
slug: "multiples-vulnerabilidades-en-el-paquete-php-de-synology"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-22 00:00:00"
fecha_publicacion_iso: "2026-12-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Apache", "Aplicación", "Confidencialidad", "Datos", "Divulgación de información", "Integridad", "Inyección", "PHP", "Remoto", "Servicios almacenamiento", "Software", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-128988", "CVE-2026-150630", "CVE-2026-150691", "CVE-2026-151070", "CVE-2026-151113"]
territorio: "Internacional"
identificador: "INCIBE-2026-1061"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-paquete-php-de-synology"
---


**INCIBE-CERT publicó el 22 de diciembre de 2026 el aviso INCIBE-2026-1061 de importancia crítica (5 sobre 5).**

## Recursos afectados

Paquetes PHP afectados en sistemas Synology:

PHP 8.2 en DSM 7.2 o posterior: versiones anteriores a la 8.2.37-0173.

PHP 8.2 en DSM Enterprise 1.0 o posterior: versiones anteriores a la 8.2.37-0136.

PHP 8.3: versiones anteriores a la 8.3.38-0053.

PHP 8.4: versiones anteriores a la 8.4.29-0053.

Glacier Backup, Hyper Backup y Mail Station no están afectados.

## Descripción

KentarouTakeda, Kangjun Heo y Richard Stanway, entre otros investigadores, han informado sobre 5 vulnerabilidades de severidad crítica en PHP, según CVSS 4.0. Synology ha publicado actualizaciones del paquete PHP para DSM y DSM Enterprise que corrigen estos fallos.

En aplicaciones que utilizan el juego de caracteres gb18030 para conectarse a MySQL, un atacante podría inyectar instrucciones SQL para consultar o modificar datos sin autorización. Synology descarta que las otras 4 vulnerabilidades puedan explotarse en sus paquetes por las vías descritas.

## Solución

Abrir el Centro de paquetes, seleccionar Instalado y pulsar Actualizar en cada paquete PHP afectado. Comprobar que la versión instalada sea la indicada para cada rama o una posterior:

PHP 8.2 en DSM 7.2 o posterior: 8.2.37-0173.

PHP 8.2 en DSM Enterprise 1.0 o posterior: 8.2.37-0136.

PHP 8.3: 8.3.38-0053.

PHP 8.4: 8.4.29-0053.

Hasta completar la actualización, Synology recomienda evitar el uso del juego de caracteres gb18030 en las conexiones a MySQL para mitigar el riesgo asociado a [CVE-2026-151070](https://www.cve.org/CVERecord?id=CVE-2026-151070).

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-151070](https://www.cve.org/CVERecord?id=CVE-2026-151070) | Crítica | No | SYNOLOGY |
| [CVE-2026-128988](https://www.cve.org/CVERecord?id=CVE-2026-128988) | Crítica | No | SYNOLOGY |
| [CVE-2026-150630](https://www.cve.org/CVERecord?id=CVE-2026-150630) | Crítica | No | SYNOLOGY |
| [CVE-2026-150691](https://www.cve.org/CVERecord?id=CVE-2026-150691) | Crítica | No | SYNOLOGY |
| [CVE-2026-151113](https://www.cve.org/CVERecord?id=CVE-2026-151113) | Crítica | No | SYNOLOGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-paquete-php-de-synology).
