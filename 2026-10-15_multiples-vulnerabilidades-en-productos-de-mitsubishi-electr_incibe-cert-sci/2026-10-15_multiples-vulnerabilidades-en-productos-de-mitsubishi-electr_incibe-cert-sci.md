---
titulo: "Múltiples vulnerabilidades en productos de Mitsubishi Electric"
slug: "multiples-vulnerabilidades-en-productos-de-mitsubishi-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-15 00:00:00"
fecha_publicacion_iso: "2026-10-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2023-4863", "CVE-2026-16436", "CVE-2026-16437", "CVE-2026-16438"]
territorio: "Internacional"
identificador: "INCIBE-2026-744"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mitsubishi-3"
---


**INCIBE-CERT publicó el 15 de octubre de 2026 el aviso INCIBE-2026-744 de importancia crítica (5 sobre 5).**

## Recursos afectados

GENESIS, versiones 11.03 y anteriores.

GENESIS64, versiones comprendidas entre la 10.97 y la 10.97.2 para [CVE-2023-4863](https://www.cve.org/CVERecord?id=CVE-2023-4863), y versiones 10.97.3 y anteriores para el resto de vulnerabilidades.

ICONICS Suite, versiones comprendidas entre la 10.97 y la 10.97.2 para [CVE-2023-4863](https://www.cve.org/CVERecord?id=CVE-2023-4863), y versiones 10.97.3 y anteriores para el resto de vulnerabilidades.

Hyper Historian, AnalytiX y MobileHMI, versiones 10.97.3 y anteriores.

IoTWorX, versiones 10.97.3 y anteriores.

MC Works64, todas las versiones.

GENESIS32 y BizViz, todas las versiones.

## Descripción

Mitsubishi Electric ha publicado 4 vulnerabilidades: 3 de severidad crítica y una de severidad alta que, en caso de ser explotadas, podrían permitir la ejecución de código arbitrario, eludir la autenticación o realizar operaciones no autorizadas. Su explotación podría provocar la divulgación, modificación, destrucción o eliminación de información y una denegación de servicio (DoS).

## Solución

Actualizar los productos afectados a las siguientes versiones:

GENESIS: versión 11.04 o posterior.

GENESIS64, ICONICS Suite, Hyper Historian, AnalytiX y MobileHMI: ICONICS Suite 10.98 o posterior.

IoTWorX: versión 10.98 o posterior.

[CVE-2023-4863](https://www.cve.org/CVERecord?id=CVE-2023-4863) está corregida en ICONICS Suite 10.97.3 y posteriores.

No está previsto publicar actualizaciones para MC Works64, GENESIS32 y BizViz. Mitsubishi Electric recomienda aplicar las medidas de mitigación indicadas en el boletín o migrar a GENESIS64 o GENESIS.

Entre las medidas recomendadas se encuentran restringir el acceso físico y lógico a los equipos, bloquear las conexiones procedentes de redes no confiables, utilizar cortafuegos o VPN y permitir el inicio de sesión únicamente a administradores autorizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2023-4863](https://www.cve.org/CVERecord?id=CVE-2023-4863) | Crítica | No | MITSUBISHI ELECTRIC |
| [CVE-2026-16436](https://www.cve.org/CVERecord?id=CVE-2026-16436) | Crítica | No | MITSUBISHI ELECTRIC |
| [CVE-2026-16438](https://www.cve.org/CVERecord?id=CVE-2026-16438) | Crítica | No | MITSUBISHI ELECTRIC |
| [CVE-2026-16437](https://www.cve.org/CVERecord?id=CVE-2026-16437) | Alta | No | MITSUBISHI ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mitsubishi-3).
