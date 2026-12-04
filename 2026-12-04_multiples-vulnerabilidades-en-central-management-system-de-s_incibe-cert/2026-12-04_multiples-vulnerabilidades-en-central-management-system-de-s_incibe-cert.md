---
titulo: "Múltiples vulnerabilidades en Central Management System de Synology"
slug: "multiples-vulnerabilidades-en-central-management-system-de-synology"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-04 00:00:00"
fecha_publicacion_iso: "2026-12-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Confidencialidad", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Divulgación de información", "Integridad", "Inyección", "Permisos", "Vulnerabilidad"]
cve: ["CVE-2026-13660", "CVE-2026-18919", "CVE-2026-19214", "CVE-2026-19215", "CVE-2026-19216"]
territorio: "Internacional"
identificador: "INCIBE-2026-983"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-central-management-system-de-synology"
---


**INCIBE-CERT publicó el 4 de diciembre de 2026 el aviso INCIBE-2026-983 de importancia crítica (5 sobre 5).**

## Recursos afectados

Central Management System para DSM 7.4, 7.3 y 7.2, versiones del paquete anteriores a la 3.2.1-1259.

Central Management System para DSM 7.1, versiones del paquete anteriores a la 3.1.2-1025.

Central Management System para DSM 6.2, versiones del paquete anteriores a la 2.1.5-0744.

## Descripción

Synology ha publicado 8 vulnerabilidades en el paquete Central Management System de DiskStation Manager (DSM), 5 de severidad crítica y 3 altas. Las vulnerabilidades críticas permitirían a un usuario remoto autenticado escribir archivos o provocar una denegación de servicio. Cuatro de ellas también permitirían leer archivos. Además, uno de los fallos de severidad alta permitiría a un atacante remoto sin autenticar leer archivos y escribir en un conjunto limitado de ellos.

## Solución

Actualizar el paquete Central Management System desde el Centro de paquetes de DSM. La versión que debe instalarse depende de la rama del sistema operativo:

DSM 7.4, 7.3 y 7.2: instalar Central Management System 3.2.1-1259 o posterior.

DSM 7.1: instalar Central Management System 3.1.2-1025 o posterior.

DSM 6.2: instalar Central Management System 2.1.5-0744 o posterior.

Synology no ha publicado medidas de mitigación alternativas a la actualización.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-18919](https://www.cve.org/CVERecord?id=CVE-2026-18919) | Crítica | No | SYNOLOGY |
| [CVE-2026-19214](https://www.cve.org/CVERecord?id=CVE-2026-19214) | Crítica | No | SYNOLOGY |
| [CVE-2026-19215](https://www.cve.org/CVERecord?id=CVE-2026-19215) | Crítica | No | SYNOLOGY |
| [CVE-2026-19216](https://www.cve.org/CVERecord?id=CVE-2026-19216) | Crítica | No | SYNOLOGY |
| [CVE-2026-13660](https://www.cve.org/CVERecord?id=CVE-2026-13660) | Crítica | No | SYNOLOGY |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-central-management-system-de-synology).
