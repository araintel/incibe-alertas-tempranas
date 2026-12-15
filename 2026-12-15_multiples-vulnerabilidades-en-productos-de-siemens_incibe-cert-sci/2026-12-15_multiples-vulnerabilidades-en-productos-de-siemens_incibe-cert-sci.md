---
titulo: "Múltiples vulnerabilidades en productos de Siemens"
slug: "multiples-vulnerabilidades-en-productos-de-siemens"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-15 00:00:00"
fecha_publicacion_iso: "2026-12-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Divulgación de información", "Inyección", "Microsoft", "RCE", "Siemens", "Sistemas de control industrial", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-142748", "CVE-2026-145705"]
territorio: "Internacional"
identificador: "INCIBE-2026-1023"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-2"
---


**INCIBE-CERT publicó el 15 de diciembre de 2026 el aviso INCIBE-2026-1023 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes familias están afectadas por [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) y [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705):

Desigo CC, todas las versiones de las ramas V8, V9 y V10.

SENTRON Powermanager, todas las versiones de las ramas V8, V9 y V10.

SiPass, todas las versiones.

Siveillance Video, todas las versiones.

En SIPORT, todas las versiones están afectadas únicamente por [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705).

## Descripción

Siemens ha publicado un aviso sobre 2 vulnerabilidades, 1 de severidad crítica y 1 alta, en componentes de Microsoft utilizados por varios de sus productos. Un atacante remoto sin autenticar podría ejecutar código arbitrario en el servidor o acceder a información confidencial, según la vulnerabilidad explotada.

## Solución

Instalar mediante Windows Update las últimas actualizaciones de seguridad de Windows y .NET Framework en los servidores de Desigo CC, SENTRON Powermanager, SiPass y Siveillance Video. En SIPORT, instalar las actualizaciones de Windows.

En los equipos que requieren las dos correcciones, comprobar por separado la actualización de Windows y la actualización de .NET Framework correspondiente a la versión instalada. Reiniciar los equipos tras aplicar los parches.

Si no es posible actualizar de inmediato, aplicar las medidas temporales del boletín de Siemens:

Restringir el acceso al servidor y a las aplicaciones de Internet Information Services (IIS) a equipos y redes de confianza mediante reglas de cortafuegos, una VPN o una lista de direcciones IP permitidas. Evitar la exposición directa a Internet.

Para [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705), valorar la desactivación temporal de HTTP/2 y HTTP/3 en HTTP.sys. Comprobar antes la compatibilidad con los servicios que utilicen estos protocolos y reiniciar los equipos tras el cambio.

Si se han podido divulgar datos de configuración, investigar el posible compromiso y sustituir las claves de máquina de ASP.NET y las credenciales de bases de datos que hayan podido quedar expuestas. La instalación del parche no invalida las credenciales anteriores.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | SIEMENS |
| [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705) | Alta | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-2).
