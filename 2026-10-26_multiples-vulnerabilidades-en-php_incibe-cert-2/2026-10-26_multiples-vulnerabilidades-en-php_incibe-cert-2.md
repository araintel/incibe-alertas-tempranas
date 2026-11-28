---
titulo: "[Actualización 26/10/2026] Múltiples vulnerabilidades en PHP"
slug: "actualizacion-26-10-2026-multiples-vulnerabilidades-en-php"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-762"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-762 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las versiones afectadas de las ramas mantenidas son PHP 8.2.x anterior a 8.2.35, PHP 8.3.x anterior a 8.3.36, PHP 8.4.x anterior a 8.4.27 y PHP 8.5.x anterior a 8.5.12.

PHP considera en riesgo las instalaciones que procesan solicitudes web, incluidas las que utilizan PHP-FPM, Apache mod_php, php-cgi, FrankenPHP y LiteSpeed. El riesgo es mayor en Apache mod_php.

PHP 8.1 y las ramas anteriores ya no reciben actualizaciones regulares del proyecto. PHP ha publicado parches de código fuente para las ramas 7.4, 8.0 y 8.1; otros sistemas pueden disponer de retroportaciones de sus distribuidores o proveedores de soporte.

## Descripción

PHP ha publicado dos vulnerabilidades críticas en su núcleo que pueden permitir a un atacante remoto no autenticado ejecutar código con los privilegios del proceso web. Ambas tienen una puntuación CVSS v4.0 de 9,2.

Se han comunicado ataques contra servidores PHP antes de la publicación de las actualizaciones. La actividad reportada se refiere al conjunto de vulnerabilidades y no identifica por separado cuál de los dos CVE se utilizó en cada caso.

## Solución

Aplicar las versiones corregidas cuando estén disponibles. El equipo de seguridad prevé publicar parches el 21 de octubre de 2026, incluidos parches retrocompatibles para las ramas PHP 7.4, 8.0 y 8.1. Se añadirán las versiones corregidas exactas cuando se publiquen.

[Actualización 21/10/2026]

Ya se encuentra disponible la actualización que soluciona las vulnerabilidades mencionadas en este aviso.

Se recomienda actualizar PHP de inmediato a la versión corregida correspondiente a su rama: 8.5.12, 8.4.27, 8.3.36 o 8.2.35. Para Linux/Debian, consulte la página de descargas de PHP. Si utiliza paquetes de una distribución o un proveedor de soporte LTS, compruebe que incluyen las correcciones.

Para PHP 8.1, 8.0 y 7.4, PHP ofrece parches de código fuente retroportados: PHP 8.1, PHP 8.0 y PHP 7.4. Si su proveedor no ofrece una versión corregida, contacte con él o migre a una rama mantenida. PHP advierte de que el repositorio voluntario rpms.remirepo.net no dispondrá de actualizaciones hoy; recomienda utilizar los paquetes de la distribución o compilar PHP desde el código fuente.

Medidas temporales si no es posible actualizar inmediatamente

Para [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618), PHP señala memory_limit=-1, aplicado de forma administrativa, como mitigación de configuración principal. Reiniciar los procesos y compruebe que ninguna configuración de aplicación, directorio o pool vuelve a establecer un límite finito. memory_limit=128M no desactiva la vulnerabilidad. El valor -1 no es una solución completa y puede aumentar el consumo de memoria del servidor.

Mantener post_max_size en un valor bajo: PHP recomienda 8 MB si no se permiten cargas de archivos y 32 MB si son necesarias. Mantenga upload_max_filesize por debajo de post_max_size y aplique límites en el servidor web o proxy al tamaño de la solicitud ya decodificada, campos, partes multipart, cabeceras y profundidad de anidamiento. Estos controles deben contemplar solicitudes sin una cabecera Content-Length válida. Si la aplicación no necesita formularios multipart, bloquearlos antes de que lleguen a PHP.

No utilizar RLIMIT_AS ni RLIMIT_DATA: pueden provocar fallos de asignación que activen la ruta vulnerable. Los límites de memoria de co…

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PHP |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PHP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-php).
