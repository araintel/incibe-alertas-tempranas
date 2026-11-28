---
titulo: "Múltiples vulnerabilidades en productos de Synology"
slug: "multiples-vulnerabilidades-en-productos-de-synology"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Divulgación de información", "Inyección", "Servicios almacenamiento", "Vulnerabilidad"]
cve: ["CVE-2026-120382", "CVE-2026-76954"]
territorio: "Internacional"
identificador: "INCIBE-2026-920"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-synology"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-920 de importancia crítica (5 sobre 5).**

## Recursos afectados

Servicio OAuth, SA-26:21. BeeStation OS 1.5 y DSM 7.1, 7.2.1, 7.2.2, 7.3 y 7.4. La descripción técnica incluye también DSM anterior a 6.2.4-25556-9.

NGINX con HTTP/2, SA-26:20. APM 1.2 y 2.0, BeeStation OS 1.5, DSM Enterprise 1.0 y DSM 7.1, 7.2.1, 7.2.2, 7.3 y 7.4.

API de autenticación y servicio rsync, SA-26:19. DSM 7.2.1, 7.2.2, 7.3 y 7.4 anteriores a las compilaciones corregidas de cada rama.

## Descripción

Synology ha publicado 4 vulnerabilidades, 2 de severidad crítica y 2 altas según la puntuación individual...

## Solución

Servicio OAuth. Desactivar temporalmente el paquete OAuth Service.

NGINX con HTTP/2. Desactivar HTTP/2 en Panel de control > Red > Conectividad.

Correcciones de OAuth y NGINX. Synology prevé publicar DSM 7.4.1-90080-2 y 7.3.2-86009-6 a más tardar el 20 de noviembre. En DSM 7.2.1 y 7.2.2 recomienda migrar a 7.3.2-86009-6 o posterior cuando esté disponible. En los productos pendientes de parche, mantener la mitigación correspondiente y comprobar la disponibilidad en el boletín.

API de autenticación y rsync. Las correcciones ya están disponibles en DSM 7.4.1-90080-1, 7.3.2-86009-5, 7.2.2-72806-10 y 7.2.1-69057-13, o versiones posteriores de la misma rama.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-120382](https://www.cve.org/CVERecord?id=CVE-2026-120382) | Crítica | No | SYNOLOGY |
| [CVE-2026-76954](https://www.cve.org/CVERecord?id=CVE-2026-76954) | Crítica | No | SYNOLOGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-synology).
