---
titulo: "Múltiples vulnerabilidades en Instant On APs de HPE Networking"
slug: "multiples-vulnerabilidades-en-instant-on-aps-de-hpe-networking"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-30 00:00:00"
fecha_publicacion_iso: "2026-09-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Inyección", "SSRF", "Vulnerabilidad", "Wireless"]
cve: ["CVE-2026-76721", "CVE-2026-76722", "CVE-2026-76723", "CVE-2026-76724", "CVE-2026-76725"]
territorio: "Internacional"
identificador: "INCIBE-2026-681"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-instant-aps-de-hpe-networking"
---


**INCIBE-CERT publicó el 30 de septiembre de 2026 el aviso INCIBE-2026-681 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Networking Instant On APs, versiones 3.4.1.0 y anteriores.

## Descripción

HPE Networking ha publicado 18 vulnerabilidades: 5 de severidad crítica, 3 de severidad alta, 7 de severidad media y 3 de severidad baja que, en caso de ser explotadas, podrían permitir eludir controles de acceso, ejecutar código o comandos con privilegios elevados, escalar privilegios, realizar solicitudes desde el servidor (SSRF), acceder a información sensible o provocar una denegación de servicio (DoS).

## Solución

Actualizar HPE Networking Instant On APs a la versión 3.4.2.0 o posterior.

Las correcciones se aplicarán automáticamente a los puntos de acceso afectados mediante el portal de gestión en la nube Instant On.

Como medida de mitigación, HPE recomienda restringir las interfaces de administración web a un segmento o VLAN de capa 2 dedicado y aplicar políticas de cortafuegos en la capa 3 y superiores, junto con mecanismos de registro y seguimiento de las actividades de los usuarios.

Los sistemas que hayan alcanzado el fin de su mantenimiento o soporte deben migrarse a una versión compatible.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76721](https://www.cve.org/CVERecord?id=CVE-2026-76721) | Crítica | No | HPE |
| [CVE-2026-76722](https://www.cve.org/CVERecord?id=CVE-2026-76722) | Crítica | No | HPE |
| [CVE-2026-76723](https://www.cve.org/CVERecord?id=CVE-2026-76723) | Crítica | No | HPE |
| [CVE-2026-76724](https://www.cve.org/CVERecord?id=CVE-2026-76724) | Crítica | No | HPE |
| [CVE-2026-76725](https://www.cve.org/CVERecord?id=CVE-2026-76725) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-instant-aps-de-hpe-networking).
