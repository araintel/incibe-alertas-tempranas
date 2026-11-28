---
titulo: "Múltiples vulnerabilidades en PHP"
slug: "multiples-vulnerabilidades-en-php"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-20 00:00:00"
fecha_publicacion_iso: "2026-11-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Aplicación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-115560", "CVE-2026-126714", "CVE-2026-129182", "CVE-2026-129289", "CVE-2026-129474", "CVE-2026-129481", "CVE-2026-129496"]
territorio: "Internacional"
identificador: "INCIBE-2026-926"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php-0"
---


**INCIBE-CERT publicó el 20 de noviembre de 2026 el aviso INCIBE-2026-926 de importancia crítica (5 sobre 5).**

## Recursos afectados

PHP 8.2 anterior a 8.2.36.

PHP 8.3 anterior a 8.3.37.

PHP 8.4 anterior a 8.4.28.

PHP 8.5 anterior a 8.5.13.

La afectación varía según la vulnerabilidad, las extensiones habilitadas y la configuración. Algunas vulnerabilidades también están presentes en ramas anteriores sin soporte.

## Descripción

PHP ha publicado correcciones para 18 vulnerabilidades. De las 17 propias de PHP, 7 son de severidad crítica, 4 altas y 6 medias. La restante afecta a la biblioteca incluida uriparser. Según la configuración, un atacante remoto podría ejecutar código con los permisos del proceso PHP, alterar sesiones o interrumpir las aplicaciones web alojadas en el servidor.

## Solución

Actualizar a PHP 8.2.36, 8.3.37, 8.4.28 u 8.5.13, según la rama instalada. PHP 8.6.0 también incorpora las correcciones. Para instalaciones en ramas sin soporte, migrar a una rama mantenida. Si PHP procede de una distribución, aplicar el paquete de seguridad indicado por su proveedor.

Para PHP-FPM, si la actualización debe aplazarse, desactivar temporalmente la reutilización de conexiones FastCGI entre el servidor web y PHP-FPM. Esta medida solo mitiga la vulnerabilidad de interpretación de peticiones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-115560](https://www.cve.org/CVERecord?id=CVE-2026-115560) | Crítica | No | PHP |
| [CVE-2026-126714](https://www.cve.org/CVERecord?id=CVE-2026-126714) | Crítica | No | PHP |
| [CVE-2026-129182](https://www.cve.org/CVERecord?id=CVE-2026-129182) | Crítica | No | PHP |
| [CVE-2026-129289](https://www.cve.org/CVERecord?id=CVE-2026-129289) | Crítica | No | PHP |
| [CVE-2026-129474](https://www.cve.org/CVERecord?id=CVE-2026-129474) | Crítica | No | PHP |
| [CVE-2026-129481](https://www.cve.org/CVERecord?id=CVE-2026-129481) | Crítica | No | PHP |
| [CVE-2026-129496](https://www.cve.org/CVERecord?id=CVE-2026-129496) | Crítica | No | PHP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php-0).
