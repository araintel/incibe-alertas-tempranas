---
titulo: "Múltiples vulnerabilidades en SMART EMS de Welotec"
slug: "multiples-vulnerabilidades-en-smart-ems-de-welotec"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "PHP", "RCE", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-813"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-smart-ems-de-welotec"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-813 de importancia crítica (5 sobre 5).**

## Recursos afectados

SMART EMS Web Application: todas las versiones anteriores a 3.5.4.

## Descripción

lcfr-hax, sagitzadik-wiz, tomash-areion y amyb-oai han informado sobre 2 vulnerabilidades de severidad crítica en PHP, conocidas como PHP2Shell, que afectan a SMART EMS de Welotec. Su explotación podría permitir ejecutar código remotamente sin autenticación, con los permisos del proceso PHP y del contenedor de la aplicación.

## Solución

Actualizar SMART EMS a la versión 3.5.4 o posterior, según el documento CSAF del fabricante.

Mientras se aplica la actualización, evitar la exposición directa de su interfaz web a Internet y restringir el acceso a equipos de administración de confianza mediante segmentación, cortafuegos o VPN.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | WELOTEC |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | WELOTEC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-smart-ems-de-welotec).
