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

Servicio OAuth: BeeStation OS 1.5 y DiskStation Manager (DSM) 7.1, 7.2.1, 7.2.2, 7.3 y 7.4. La descripción técnica también identifica DSM 6.2.4 anterior a 6.2.4-25556-9.

NGINX con HTTP/2 habilitado: APM 1.2 y 2.0, BeeStation OS 1.5, DSM Enterprise 1.0 y DSM 7.1, 7.2.1, 7.2.2, 7.3 y 7.4.

API de autenticación y servicio rsync: DSM 7.2.1, 7.2.2, 7.3 y 7.4 en versiones anteriores a las compilaciones corregidas de cada rama.

## Descripción

Nguyễn Bá Nam Dũng y Hà Thế Long, de Viettel Cyber Security Research Lab, y Warisse Valentin han...

## Solución

DSM 7.4 y 7.3: actualizar a 7.4.1-90080 Update 2 o 7.3.2-86009 Update 6, respectivamente, o a una versión posterior de la misma rama. Ambas actualizaciones están disponibles desde el 20 de noviembre, corrigen los fallos de OAuth y NGINX e incluyen las correcciones anteriores de la API de autenticación y rsync. La instalación reinicia el equipo.

DSM 7.2.1 y 7.2.2: para cubrir los 3 boletines, Synology recomienda migrar a DSM 7.3.2-86009 Update 6 o posterior si el modelo lo admite. En equipos que deban permanecer en 7.2, las versiones 7.2.1-69057 Update 13 y 7.2.2-72806 Update 10 corrigen los dos fallos de SA-26:19. Los boletines mantienen en curso las correcciones de OAuth y NGINX para estas ramas.

Mientras el equipo carezca de la corrección de OAuth, desactivar el paquete OAuth Service. Para el fallo de NGINX, deshabilitar HTTP/2 en Panel de control > Red > Conectividad, cuando el producto disponga de esa opción.

Para DSM 7.1 y BeeStation OS 1.5, seguir la disponibilidad de ambas correcciones. Para APM 1.2, APM 2.0 y DSM Enterprise 1.0, la corrección pendiente corresponde a NGINX.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-120382](https://www.cve.org/CVERecord?id=CVE-2026-120382) | Crítica | No | SYNOLOGY |
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | SYNOLOGY |
| [CVE-2026-76954](https://www.cve.org/CVERecord?id=CVE-2026-76954) | Crítica | No | SYNOLOGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-synology-0).
