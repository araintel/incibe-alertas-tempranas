---
titulo: "[Actualización 27/11/2026] Múltiples vulnerabilidades en productos de Synology"
slug: "actualizacion-27-11-2026-multiples-vulnerabilidades-en-productos-de-synology"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-27 00:00:00"
fecha_publicacion_iso: "2026-11-27T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Disponibilidad", "Divulgación de información", "Inyección", "RCE", "Servicios almacenamiento", "Vulnerabilidad"]
cve: ["CVE-2026-120382", "CVE-2026-123007", "CVE-2026-76954"]
territorio: "Internacional"
identificador: "INCIBE-2026-938"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-synology-0"
---


**INCIBE-CERT publicó el 27 de noviembre de 2026 el aviso INCIBE-2026-938 de importancia crítica (5 sobre 5).**

## Recursos afectados

[Actualización 27/11/2026]

Servicio OAuth (SA-26:21): BeeStation OS 1.5 y DiskStation Manager (DSM) 7.1, 7.2.1, 7.2.2, 7.3 y 7.4, anteriores a las compilaciones indicadas en Solución.

NGINX con HTTP/2 (SA-26:20): las mismas ramas de BeeStation OS y DSM, además de ActiveProtect Manager (APM) 1.0, 1.1, 1.2 y 2.0, y DSM Enterprise 1.0.

Los fallos de la API de autenticación y de rsync (SA-26:19) afectan a DSM anterior a 7.2.1-69057-13, 7.2.2-72806-10, 7.3.2-86009-5 o 7.4.1-90080-1, según la rama.

## Descripción

Nguyễn Bá Nam Dũng y Hà Thế Long, de Viettel Cyber Security Research Lab, y Warisse Valentin han informado sobre los fallos recogidos en el boletín SA-26:19. En conjunto, los 3 boletines de Synology abordan 4 vulnerabilidades, 3 de severidad crítica y 1 alta al priorizar CVSS 4.0 cuando está disponible. Su explotación podría permitir a un atacante remoto sin autenticar leer o modificar archivos e interrumpir servicios. En los productos que utilizan NGINX con HTTP/2, también podría permitir la ejecución remota de código en determinadas condiciones.

## Solución

[Actualización 27/11/2026]

Para corregir tanto OAuth como NGINX, instalar la versión indicada o una posterior de la rama correspondiente:

BeeStation OS 1.5: 1.5.6-68000.

DSM 7.1: 7.1.1-42962 Update 10.

DSM 7.2.1: 7.2.1-69057 Update 14.

DSM 7.2.2: 7.2.2-72806 Update 11.

DSM 7.3: 7.3.2-86009 Update 6.

DSM 7.4: 7.4.1-90080 Update 2.

Para DSM 7.2.1 y 7.2.2, Synology sigue recomendando migrar a DSM 7.3.2-86009 Update 6 o posterior cuando el modelo lo permita.

Para corregir NGINX en APM 1.0, 1.1, 1.2 y 2.0, actualizar a APM 2.0.2-88107 o posterior. Para DSM Enterprise 1.0, Synology mantiene la corrección en curso.

Hasta aplicar el parche correspondiente, desactivar HTTP/2 en Panel de control > Red > Conectividad para mitigar el fallo de NGINX, cuando el producto disponga de esa opción. Para mitigar el fallo de OAuth, desactivar el paquete OAuth Service.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-120382](https://www.cve.org/CVERecord?id=CVE-2026-120382) | Crítica | No | SYNOLOGY |
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | SYNOLOGY |
| [CVE-2026-76954](https://www.cve.org/CVERecord?id=CVE-2026-76954) | Crítica | No | SYNOLOGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-synology-0).
