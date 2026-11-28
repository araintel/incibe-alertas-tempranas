---
titulo: "Impacto de vulnerabilidades críticas de PHP en productos de Synology"
slug: "impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-synology"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-23 00:00:00"
fecha_publicacion_iso: "2026-10-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-774"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-synology"
---


**INCIBE-CERT publicó el 23 de octubre de 2026 el aviso INCIBE-2026-774 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los siguientes paquetes de DSM, en versiones anteriores a las corregidas:

PHP 7.4, PHP 8.0, PHP 8.1, PHP 8.2, PHP 8.3 y PHP 8.4.

Mail Station.

Synology Calendar.

PHP 7.3 también está afectado y no dispone de corrección por haber finalizado su vida útil.

## Descripción

Synology ha publicado un aviso sobre dos vulnerabilidades críticas de PHP que afectan a varios paquetes de DSM y podrían permitir la ejecución remota de código. El fabricante ha publicado versiones corregidas para los paquetes con soporte.

## Solución

Actualizar a las siguientes versiones corregidas o posteriores:

Synology Calendar: 3.0.4-21435.

Mail Station: 30000002.3.19-20333.

PHP 7.4: 7.4.33-0131.

PHP 8.0: 8.0.30-0122.

PHP 8.1: 8.1.34-0120.

PHP 8.2: 8.2.35-0171.

PHP 8.3: 8.3.36-0051.

PHP 8.4: 8.4.27-0051.

Sustituir PHP 7.3 por una rama con soporte y corregida, comprobando la compatibilidad de las aplicaciones.

Consultar el boletín de Synology para obtener las actualizaciones correspondientes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No definido | Synology |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No definido | Synology |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-synology).
