---
titulo: "Múltiples vulnerabilidades en productos de Schneider Electric"
slug: "multiples-vulnerabilidades-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-08 00:00:00"
fecha_publicacion_iso: "2026-09-08T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Escalada de privilegios", "Infraestructura crítica", "Inyección", "RCE", "Schneider Electric", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-19233", "CVE-2026-3869", "CVE-2026-77120", "CVE-2026-8044"]
territorio: "Internacional"
identificador: "INCIBE-2026-609"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-12"
---


**INCIBE-CERT publicó el 8 de septiembre de 2026 el aviso INCIBE-2026-609 de importancia crítica (5 sobre 5).**

## Recursos afectados

EcoStruxure™ IT Data Center Expert (anteriormente conocida como StruxureWare Data Center Expert): versión 9.1.2 y anteriores;

PowerLogic T300: versión 2.9.8-5620 y anteriores;

Modicon M580: todas las versiones con un nivel de aplicación inferior a 4.00;

Modicon M580 Safety: todas las versiones con un nivel de aplicación inferior a 4.20.

## Descripción

Schneider Electric ha publicado 4 vulnerabilidades: 1 de severidad crítica y 3 de severidad alta que, en caso de ser explotadas podrían permitir a un atacante ejecutar comandos del sistema operativo, ejecutar código, acceder a información del servidor, escalar privilegios o provocar la pérdida de confidencialidad, integridad y disponibilidad del PLC.

## Solución

EcoStruxure™ IT Data Center Expert (anteriormente conocida como StruxureWare Data Center Expert): actualizar a la versión 9.2;

PowerLogic T300: actualizar a la versión 2.9.8-5621;

Modicon M580: asegurarse de utilizar la versión 4.10 o superior del firmware y actualizar el proyecto de la aplicación al nivel 4.00 o superior;

Modicon M580 Safety: asegurarse de utilizar la versión 4.21 o superior del firmware y actualizar el proyecto de la aplicación al nivel 4.20 o superior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-3869](https://www.cve.org/CVERecord?id=CVE-2026-3869) | Crítica | No | SCHNEIDER ELECTRIC |
| [CVE-2026-19233](https://www.cve.org/CVERecord?id=CVE-2026-19233) | Alta | No | SCHNEIDER ELECTRIC |
| [CVE-2026-8044](https://www.cve.org/CVERecord?id=CVE-2026-8044) | Alta | No | SCHNEIDER ELECTRIC |
| [CVE-2026-77120](https://www.cve.org/CVERecord?id=CVE-2026-77120) | Alta | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-12).
