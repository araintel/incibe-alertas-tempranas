---
titulo: "[Actualización 13/11/2026] Múltiples vulnerabilidades en productos de Fortinet"
slug: "actualizacion-13-11-2026-multiples-vulnerabilidades-en-productos-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-13 00:00:00"
fecha_publicacion_iso: "2026-11-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-126170", "CVE-2026-126229", "CVE-2026-126253", "CVE-2026-126254", "CVE-2026-126259", "CVE-2026-126260", "CVE-2026-126261", "CVE-2026-126262"]
territorio: "Internacional"
identificador: "INCIBE-2026-855"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-4"
---


**INCIBE-CERT publicó el 13 de noviembre de 2026 el aviso INCIBE-2026-855 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones están afectadas por al menos una de las vulnerabilidades descritas.

FortiOS de 8.0.0 a 8.0.1, de 7.6.0 a 7.6.7, de 7.4.0 a 7.4.12 y de 7.2.0 a 7.2.13.

FortiManager y FortiAnalyzer de 8.0.0 a 8.0.2, de 7.6.0 a 7.6.7, de 7.4.0 a 7.4.11 y todas las versiones de la rama 7.2.

FortiManager Cloud y FortiAnalyzer Cloud de 8.0.1 a 8.0.2, de 7.6.0 a 7.6.7, de 7.4.1 a 7.4.11 y todas las versiones de la rama 7.2.

FortiAnalyzer-BigData de 7.6.0 a 7.6.2 para [CVE-2026-126170](https://www.cve.org/CVERecord?id=CVE-2026-126170). Fortinet también identifica este producto en el boletín de [CVE-2026-126260](https://www.cve.org/CVERecord?id=CVE-2026-126260), sin detallar las versiones afectadas.

FortiSASE 26.3.1 y 26.3.1_a, y todas las versiones de las ramas 26.2, 26.1, 25.4, 25.3, 25.2, 25.1.a y 25.1.

FortiSASE-Sovereign en las ramas 25, 25.3 y 25.4.

## Descripción

Fortinet ha publicado 8 vulnerabilidades de severidad crítica que, según el servicio y la configuración...

## Solución

Actualizar FortiOS a 8.0.2, 7.6.8, 7.4.13 o 7.2.14, o a una versión posterior de la rama utilizada.

Actualizar FortiManager, FortiAnalyzer y sus variantes Cloud a 7.6.8 o 7.4.12, o a una versión posterior de la rama utilizada. En la rama 7.2, migrar a una rama corregida para resolver [CVE-2026-126229](https://www.cve.org/CVERecord?id=CVE-2026-126229). En la rama 8.0, instalar 8.0.2 para aplicar las correcciones disponibles y actualizar a 8.0.3 o posterior cuando se publique la corrección de [CVE-2026-126170](https://www.cve.org/CVERecord?id=CVE-2026-126170).

Actualizar FortiAnalyzer-BigData a 7.6.3 o posterior cuando esté disponible para corregir [CVE-2026-126170](https://www.cve.org/CVERecord?id=CVE-2026-126170). Para [CVE-2026-126260](https://www.cve.org/CVERecord?id=CVE-2026-126260), confirmar con Fortinet la versión corregida aplicable a este producto.

En FortiSASE, Fortinet aplicó la corrección en 26.3.2. Para las ramas anteriores afectadas y para FortiSASE-Sovereign 25, 25.3 y 25.4, migrar a una versión corregida.

Hasta instalar la corrección de [CVE-2026-126170](https://www.cve.org/CVERecord?id=CVE-2026-126170), deshabilitar la API JSON en los perfiles de administrador afectados mediante set rpc-permit none, según el boletín FG-IR-26-219.

Para [CVE-2026-126259](https://www.cve.org/CVERecord?id=CVE-2026-126259), Fortinet ofrece un parche virtual en la actualización FMWP 26.082. Consultar el boletín FG-IR-26-273.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-126253](https://www.cve.org/CVERecord?id=CVE-2026-126253) | Crítica | No | FORTINET |
| [CVE-2026-126229](https://www.cve.org/CVERecord?id=CVE-2026-126229) | Crítica | No | FORTINET |
| [CVE-2026-126261](https://www.cve.org/CVERecord?id=CVE-2026-126261) | Crítica | No | FORTINET |
| [CVE-2026-126170](https://www.cve.org/CVERecord?id=CVE-2026-126170) | Crítica | No | FORTINET |
| [CVE-2026-126254](https://www.cve.org/CVERecord?id=CVE-2026-126254) | Crítica | No | FORTINET |
| [CVE-2026-126260](https://www.cve.org/CVERecord?id=CVE-2026-126260) | Crítica | No | FORTINET |
| [CVE-2026-126259](https://www.cve.org/CVERecord?id=CVE-2026-126259) | Crítica | No | FORTINET |
| [CVE-2026-126262](https://www.cve.org/CVERecord?id=CVE-2026-126262) | Crítica | No | FORTINET |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-4).
