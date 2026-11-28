---
titulo: "[Actualización 26/10/2026] Impacto de vulnerabilidades críticas de PHP en productos de Cisco"
slug: "actualizacion-26-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cisco", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-773"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-cisco"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-773 de importancia crítica (5 sobre 5).**

## Recursos afectados

[Actualización 09/11/2026]

Cisco identifica los siguientes productos afectados en su boletín definitivo:

Expressway Series.

Expressway Select Series.

Ultra-Reliable Wireless Backhaul (URWB).

Unified Industrial Wireless Software.

Duo Access Gateway.

Identity Services Engine (ISE) Portal Builder.

En URWB, la explotación requiere autenticación como administrador.

## Descripción

Cisco ha publicado un aviso sobre el impacto de dos vulnerabilidades críticas del núcleo de PHP en sus productos. Los fallos podrían permitir la ejecución remota de código en entornos PHP vulnerables. El fabricante ha confirmado productos afectados y continúa evaluando otros.

## Solución

[Actualización 09/11/2026]

Expressway Series y Expressway Select Series: instalar la versión 15.5.21.

URWB y Unified Industrial Wireless Software: instalar la versión 26.2.1.9.

ISE Portal Builder: Cisco ya ha desplegado la corrección. Los clientes no tienen que intervenir.

Para Duo Access Gateway, instalar la versión 3.2.0. En Windows requiere PHP 8.3.36 o posterior. La versión para Linux incorpora PHP 8.3.36.

En instalaciones de Duo Access Gateway 3.0.0 o 3.1.0 en Windows, puede actualizarse PHP a 8.3.36 mediante el instalador independiente indicado en las notas de versión de Duo.

Si se aplaza la actualización de Expressway o URWB, consultar las medidas alternativas de los registros CSCwx37062 y CSCwx37073.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No definido | CISCO |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No definido | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-cisco).
