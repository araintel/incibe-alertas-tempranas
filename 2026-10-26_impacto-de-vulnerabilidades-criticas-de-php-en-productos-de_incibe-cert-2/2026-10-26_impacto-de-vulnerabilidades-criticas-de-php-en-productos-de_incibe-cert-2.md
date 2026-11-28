---
titulo: "[Actualización 26/10/2026] Impacto de vulnerabilidades críticas de PHP en productos de Tenable"
slug: "actualizacion-26-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-tenable"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-777"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-tenable"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-777 de importancia crítica (5 sobre 5).**

## Recursos afectados

Tenable Security Center, versiones 6.9.1 y anteriores.

Tenable Enclave Security, versiones 1.9.1 y anteriores.

## Descripción

[AVISO PRELIMINAR]

Tenable ha publicado dos boletines para abordar el posible impacto de dos vulnerabilidades críticas de PHP en Tenable Security Center y Tenable Enclave Security. Los fallos podrían permitir la ejecución remota de código en entornos PHP vulnerables. El fabricante ya dispone de un parche para actualizar este componente.

## Solución

[Actualización 26/10/2026]

Aplicar el parche SC-202610.2, que actualiza PHP a la versión 8.2.35, conforme a los boletines TNS-2026-30 y TNS-2026-31.

Tenable Security Center: disponible para 6.6.0, 6.7.2, 6.8.0 y 6.9.1 sobre Oracle Linux 8 o posterior y Red Hat Enterprise Linux 8 o posterior.

Tenable Enclave Security: disponible para Security Center 6.7.5, 6.8.0 y 6.9.1 sobre Enclave Security 1.7.0, 1.8.0 y 1.9.1, respectivamente.

Seguir las instrucciones específicas para Security Center y Enclave Security. La instalación requiere detener el servicio y volver a iniciarlo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | TENABLE |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | TENABLE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-tenable).
