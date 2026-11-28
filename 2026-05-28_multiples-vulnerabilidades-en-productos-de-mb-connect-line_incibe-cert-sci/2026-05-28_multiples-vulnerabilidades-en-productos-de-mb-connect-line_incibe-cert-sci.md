---
titulo: "Múltiples vulnerabilidades en productos de MB connect line"
slug: "multiples-vulnerabilidades-en-productos-de-mb-connect-line"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-28 00:00:00"
fecha_publicacion_iso: "2026-05-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-40810", "CVE-2026-40811", "CVE-2026-40812", "CVE-2026-40813", "CVE-2026-40814", "CVE-2026-40815", "CVE-2026-40816", "CVE-2026-40817", "CVE-2026-40818", "CVE-2026-40819", "CVE-2026-40833", "CVE-2026-40834", "CVE-2026-40836", "CVE-2026-40850", "CVE-2026-40851", "CVE-2026-40852"]
territorio: "Internacional"
identificador: "INCIBE-2026-381"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mb-connect-line-3"
---


**INCIBE-CERT publicó el 28 de mayo de 2026 el aviso INCIBE-2026-381 de importancia alta (4 sobre 5).**

## Recursos afectados

mbCONNECT24:Firmware 2.20.0 y versiones anteriores.

mymbCONNECT24:Firmware 2.20.0 y versiones anteriores.

mbNET/mbNET.rokey:Firmware 8.4.4 y versiones anteriores.

mbNET.mini:Firmware 3.0.2 y versiones anteriores.

## Descripción

Moritz Abrell y Christian Zäske de SySS GmbH, en coordinación con el CERT@VDE, han reportado 41 vulnerabilidades: 16 de ellas de severidad crítica y el resto medias, en productos de MB connect line. Las vulnerabilidades más críticas permiten la explotación de inyecciones SQL y ejecución de comandos del sistema operativo. Un atacante remoto no autenticado podría comprometer la confidencialidad de la información almacenada en la base de datos, así como ejecutar código arbitrario y comprometer completamente el sistema afectado.

## Solución

MB connect line ha publicado actualizaciones de seguridad para corregir las vulnerabilidades detectadas.

mbNET/mbNET.rokey:Actualizar a la versión 8.4.5.

mbNET.mini:Actualizar a la versión 3.0.3.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-40850](https://www.cve.org/CVERecord?id=CVE-2026-40850) | Alta | No | MB connect line |
| [CVE-2026-40819](https://www.cve.org/CVERecord?id=CVE-2026-40819) | Alta | No | MB connect line |
| [CVE-2026-40818](https://www.cve.org/CVERecord?id=CVE-2026-40818) | Alta | No | MB connect line |
| [CVE-2026-40817](https://www.cve.org/CVERecord?id=CVE-2026-40817) | Alta | No | MB connect line |
| [CVE-2026-40816](https://www.cve.org/CVERecord?id=CVE-2026-40816) | Alta | No | MB connect line |
| [CVE-2026-40815](https://www.cve.org/CVERecord?id=CVE-2026-40815) | Alta | No | MB connect line |
| [CVE-2026-40814](https://www.cve.org/CVERecord?id=CVE-2026-40814) | Alta | No | MB connect line |
| [CVE-2026-40813](https://www.cve.org/CVERecord?id=CVE-2026-40813) | Alta | No | MB connect line |
| [CVE-2026-40812](https://www.cve.org/CVERecord?id=CVE-2026-40812) | Alta | No | MB connect line |
| [CVE-2026-40811](https://www.cve.org/CVERecord?id=CVE-2026-40811) | Alta | No | MB connect line |
| [CVE-2026-40810](https://www.cve.org/CVERecord?id=CVE-2026-40810) | Alta | No | MB connect line |
| [CVE-2026-40836](https://www.cve.org/CVERecord?id=CVE-2026-40836) | Alta | No | MB connect line |
| [CVE-2026-40834](https://www.cve.org/CVERecord?id=CVE-2026-40834) | Alta | No | MB connect line |
| [CVE-2026-40833](https://www.cve.org/CVERecord?id=CVE-2026-40833) | Alta | No | MB connect line |
| [CVE-2026-40851](https://www.cve.org/CVERecord?id=CVE-2026-40851) | Alta | No | MB connect line |
| [CVE-2026-40852](https://www.cve.org/CVERecord?id=CVE-2026-40852) | Alta | No | MB connect line |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mb-connect-line-3).
