---
titulo: "Múltiples vulnerabilidades en PHP"
slug: "multiples-vulnerabilidades-en-php"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Apache", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "PHP", "RCE", "Vulnerabilidad", "Web", "XSS"]
cve: ["CVE-2026-128988", "CVE-2026-150630", "CVE-2026-150691", "CVE-2026-151070", "CVE-2026-151113"]
territorio: "Internacional"
identificador: "INCIBE-2026-1053"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php-1"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1053 de importancia crítica (5 sobre 5).**

## Recursos afectados

PHP 8.2 anterior a 8.2.37.

PHP 8.3 anterior a 8.3.38.

PHP 8.4 anterior a 8.4.29.

PHP 8.5 anterior a 8.5.14.

PHP 8.6 anterior a 8.6.1.

La exposición a los fallos críticos depende de la configuración de Apache, la codificación utilizada en las conexiones a MySQL o en el sistema y la activación del compilador JIT de OPcache.

## Descripción

notr1ch, KentarouTakeda y otros investigadores han informado sobre vulnerabilidades en PHP. El proyecto ha corregido 15 vulnerabilidades, 5 de severidad crítica, 3 altas y 7 medias. Según la configuración, un atacante podría ejecutar código o comandos, consultar o modificar datos mediante inyección SQL, acceder a información de la memoria o interrumpir el servicio.

## Solución

Aplicar las actualizaciones de seguridad del 17 de diciembre mediante los paquetes oficiales de la distribución o desde el portal de descargas de PHP.

Para PHP 8.2 y 8.3, instalar 8.2.37 y 8.3.38, respectivamente.

Para PHP 8.4, instalar 8.4.29.

Para PHP 8.5 y 8.6, instalar 8.5.14 y 8.6.1, respectivamente.

Reiniciar los servicios que cargan PHP según el procedimiento de la plataforma. Verificar la versión efectiva en el servidor web y en los procesos de PHP, especialmente si coexisten varias ramas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-151113](https://www.cve.org/CVERecord?id=CVE-2026-151113) | Crítica | No | PHP |
| [CVE-2026-150630](https://www.cve.org/CVERecord?id=CVE-2026-150630) | Crítica | No | PHP |
| [CVE-2026-151070](https://www.cve.org/CVERecord?id=CVE-2026-151070) | Crítica | No | PHP |
| [CVE-2026-128988](https://www.cve.org/CVERecord?id=CVE-2026-128988) | Crítica | No | PHP |
| [CVE-2026-150691](https://www.cve.org/CVERecord?id=CVE-2026-150691) | Crítica | No | PHP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php-1).
