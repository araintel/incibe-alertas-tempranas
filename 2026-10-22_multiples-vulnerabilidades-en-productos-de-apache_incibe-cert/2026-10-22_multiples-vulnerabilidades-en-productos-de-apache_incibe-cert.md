---
titulo: "Múltiples vulnerabilidades en productos de Apache"
slug: "multiples-vulnerabilidades-en-productos-de-apache"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-22 00:00:00"
fecha_publicacion_iso: "2026-10-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Apache", "Autenticación", "Denegación de servicio - DoS - DDoS", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2025-31699", "CVE-2026-105869", "CVE-2026-111811", "CVE-2026-111813", "CVE-2026-111816", "CVE-2026-111817"]
territorio: "Internacional"
identificador: "INCIBE-2026-770"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-apache"
---


**INCIBE-CERT publicó el 22 de octubre de 2026 el aviso INCIBE-2026-770 de importancia crítica (5 sobre 5).**

## Recursos afectados

Apache Pulsar, versiones:Iguales o posteriores a 2.8.1 y anteriores a 4.0.14.

Iguales o posteriores a 4.1.0 y anteriores a 4.2.5.

Apache Traffic Server, versiones:Desde 8.0.0 hasta 8.1.11.

Desde 9.0.0 hasta 9.2.15.

Desde 10.0.0 hasta 10.1.4.

10.2.0.

## Descripción

George Chen y otros investigadores, junto con la comunidad de Apache, han informado sobre 16 vulnerabilidades en Apache Pulsar y Apache Traffic Server: 5 de severidad crítica, 9 alta y 2 media. Su explotación podría permitir obtener privilegios de superusuario, eludir controles de acceso, manipular peticiones o respuestas HTTP, acceder, modificar o eliminar información de la caché y provocar una denegación de servicio.

## Solución

Apache PulsarActualizar a 4.0.14 o 4.2.5, según la rama utilizada, o a una versión posterior que incorpore las correcciones.

Si no es posible actualizar inmediatamente, eliminar la configuración anonymousUserRole del broker y del servicio WebSocket, o restringir el acceso a sus interfaces HTTP a clientes de confianza.

Apache Traffic ServerActualizar a 9.2.16, 10.1.5 o 10.2.1, según la rama utilizada. Los usuarios de versiones anteriores deben migrar a una versión corregida.

La versión 9.2.16 no incluye la corrección de [CVE-2026-111817](https://www.cve.org/CVERecord?id=CVE-2026-111817). Para corregir esta vulnerabilidad, actualizar a 10.1.5 o 10.2.1. Si se mantiene la rama 9.2.x, mantener deshabilitada la opción proxy.config.http.drop_chunked_trailers.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-105869](https://www.cve.org/CVERecord?id=CVE-2026-105869) | Crítica | No | APACHE |
| [CVE-2026-111813](https://www.cve.org/CVERecord?id=CVE-2026-111813) | Crítica | No | APACHE |
| [CVE-2025-31699](https://www.cve.org/CVERecord?id=CVE-2025-31699) | Crítica | No | APACHE |
| [CVE-2026-111816](https://www.cve.org/CVERecord?id=CVE-2026-111816) | Crítica | No | APACHE |
| [CVE-2026-111811](https://www.cve.org/CVERecord?id=CVE-2026-111811) | Crítica | No | APACHE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-apache).
