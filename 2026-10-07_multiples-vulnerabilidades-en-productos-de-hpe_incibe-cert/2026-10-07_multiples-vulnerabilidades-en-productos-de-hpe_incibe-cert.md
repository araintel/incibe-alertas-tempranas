---
titulo: "Múltiples vulnerabilidades en productos de HPE"
slug: "multiples-vulnerabilidades-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Desbordamiento", "Escalada de privilegios", "HP", "Inyección", "Path Traversal", "Vulnerabilidad"]
cve: ["CVE-2026-76741", "CVE-2026-76742", "CVE-2026-76743", "CVE-2026-76744", "CVE-2026-76745", "CVE-2026-76746", "CVE-2026-76747", "CVE-2026-76748", "CVE-2026-76749", "CVE-2026-76750", "CVE-2026-76751", "CVE-2026-76752", "CVE-2026-76753", "CVE-2026-76754", "CVE-2026-79794", "CVE-2026-79796", "CVE-2026-79797", "CVE-2026-79798", "CVE-2026-79799", "CVE-2026-79800", "CVE-2026-79801", "CVE-2026-79802", "CVE-2026-79803", "CVE-2026-79805", "CVE-2026-79806", "CVE-2026-79807", "CVE-2026-79808", "CVE-2026-79809", "CVE-2026-79810", "CVE-2026-79811", "CVE-2026-79812", "CVE-2026-79813", "CVE-2026-79814", "CVE-2026-79815", "CVE-2026-79816", "CVE-2026-79817", "CVE-2026-79818"]
territorio: "Internacional"
identificador: "INCIBE-2026-712"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-3"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-712 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Networking AOS-Switch (AOS-S), versiones 16.11.0031 y anteriores;

HPE Networking ClearPass Policy Manager (CPPM), versiones 6.14.0 y anteriores;

HPE Networking ClearPass Policy Manager (CPPM), versiones 6.11.15 y anteriores.

## Descripción

HPE ha publicado 37 vulnerabilidades: 16 de severidad crítica, 12 de severidad alta y 9 de severidad media que, en caso de ser explotadas, podrían permitir eludir la autenticación, obtener acceso administrativo, ejecutar código o comandos, elevar privilegios, consultar o modificar archivos, acceder a información confidencial o provocar una denegación de servicio (DoS). Una de las vulnerabilidades fue notificada por Haxship1337.

## Solución

Actualizar los productos afectados a las siguientes versiones:

HPE Networking AOS-Switch: versión 16.11.0032 o posterior;

HPE Networking ClearPass Policy Manager, rama 6.14: versión 6.14.1 o posterior;

HPE Networking ClearPass Policy Manager, rama 6.11: versión 6.11.16 o posterior.

Se recomienda limitar las interfaces de administración web y de línea de comandos a una VLAN o segmento de capa 2 dedicado, controlar el acceso mediante cortafuegos y habilitar el registro y la supervisión de las actividades administrativas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76742](https://www.cve.org/CVERecord?id=CVE-2026-76742) | Crítica | No | HPE |
| [CVE-2026-76743](https://www.cve.org/CVERecord?id=CVE-2026-76743) | Crítica | No | HPE |
| [CVE-2026-76744](https://www.cve.org/CVERecord?id=CVE-2026-76744) | Crítica | No | HPE |
| [CVE-2026-76745](https://www.cve.org/CVERecord?id=CVE-2026-76745) | Crítica | No | HPE |
| [CVE-2026-76746](https://www.cve.org/CVERecord?id=CVE-2026-76746) | Crítica | No | HPE |
| [CVE-2026-76747](https://www.cve.org/CVERecord?id=CVE-2026-76747) | Crítica | No | HPE |
| [CVE-2026-79798](https://www.cve.org/CVERecord?id=CVE-2026-79798) | Crítica | No | HPE |
| [CVE-2026-76750](https://www.cve.org/CVERecord?id=CVE-2026-76750) | Crítica | No | HPE |
| [CVE-2026-76751](https://www.cve.org/CVERecord?id=CVE-2026-76751) | Crítica | No | HPE |
| [CVE-2026-76752](https://www.cve.org/CVERecord?id=CVE-2026-76752) | Crítica | No | HPE |
| [CVE-2026-76753](https://www.cve.org/CVERecord?id=CVE-2026-76753) | Crítica | No | HPE |
| [CVE-2026-76754](https://www.cve.org/CVERecord?id=CVE-2026-76754) | Crítica | No | HPE |
| [CVE-2026-79796](https://www.cve.org/CVERecord?id=CVE-2026-79796) | Crítica | No | HPE |
| [CVE-2026-79801](https://www.cve.org/CVERecord?id=CVE-2026-79801) | Crítica | No | HPE |
| [CVE-2026-79805](https://www.cve.org/CVERecord?id=CVE-2026-79805) | Crítica | No | HPE |
| [CVE-2026-79794](https://www.cve.org/CVERecord?id=CVE-2026-79794) | Crítica | No | HPE |
| [CVE-2026-76748](https://www.cve.org/CVERecord?id=CVE-2026-76748) | Alta | No | HPE |
| [CVE-2026-79797](https://www.cve.org/CVERecord?id=CVE-2026-79797) | Alta | No | HPE |
| [CVE-2026-79799](https://www.cve.org/CVERecord?id=CVE-2026-79799) | Alta | No | HPE |
| [CVE-2026-79800](https://www.cve.org/CVERecord?id=CVE-2026-79800) | Alta | No | HPE |
| [CVE-2026-79802](https://www.cve.org/CVERecord?id=CVE-2026-79802) | Alta | No | HPE |
| [CVE-2026-79803](https://www.cve.org/CVERecord?id=CVE-2026-79803) | Alta | No | HPE |
| [CVE-2026-79806](https://www.cve.org/CVERecord?id=CVE-2026-79806) | Alta | No | HPE |
| [CVE-2026-79807](https://www.cve.org/CVERecord?id=CVE-2026-79807) | Alta | No | HPE |
| [CVE-2026-79808](https://www.cve.org/CVERecord?id=CVE-2026-79808) | Alta | No | HPE |
| [CVE-2026-79809](https://www.cve.org/CVERecord?id=CVE-2026-79809) | Alta | No | HPE |
| [CVE-2026-79810](https://www.cve.org/CVERecord?id=CVE-2026-79810) | Alta | No | HPE |
| [CVE-2026-79811](https://www.cve.org/CVERecord?id=CVE-2026-79811) | Alta | No | HPE |
| [CVE-2026-76741](https://www.cve.org/CVERecord?id=CVE-2026-76741) | Media | No | HPE |
| [CVE-2026-76749](https://www.cve.org/CVERecord?id=CVE-2026-76749) | Media | No | HPE |
| [CVE-2026-79812](https://www.cve.org/CVERecord?id=CVE-2026-79812) | Media | No | HPE |
| [CVE-2026-79813](https://www.cve.org/CVERecord?id=CVE-2026-79813) | Media | No | HPE |
| [CVE-2026-79814](https://www.cve.org/CVERecord?id=CVE-2026-79814) | Media | No | HPE |
| [CVE-2026-79815](https://www.cve.org/CVERecord?id=CVE-2026-79815) | Media | No | HPE |
| [CVE-2026-79816](https://www.cve.org/CVERecord?id=CVE-2026-79816) | Media | No | HPE |
| [CVE-2026-79817](https://www.cve.org/CVERecord?id=CVE-2026-79817) | Media | No | HPE |
| [CVE-2026-79818](https://www.cve.org/CVERecord?id=CVE-2026-79818) | Media | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-3).
