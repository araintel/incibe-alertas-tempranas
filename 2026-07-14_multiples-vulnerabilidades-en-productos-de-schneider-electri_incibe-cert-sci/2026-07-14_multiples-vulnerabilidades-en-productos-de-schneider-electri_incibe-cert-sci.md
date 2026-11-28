---
titulo: "Múltiples vulnerabilidades en productos de Schneider Electric"
slug: "multiples-vulnerabilidades-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-14 00:00:00"
fecha_publicacion_iso: "2026-07-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Autenticación", "Código arbitrario", "Escalada de privilegios", "RCE", "SCADA", "Schneider Electric", "Sistemas de control industrial"]
cve: ["CVE-2026-12927", "CVE-2026-14354"]
territorio: "Internacional"
identificador: "INCIBE-2026-485"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-10"
---


**INCIBE-CERT publicó el 14 de julio de 2026 el aviso INCIBE-2026-485 de importancia alta (4 sobre 5).**

## Recursos afectados

IGSS Definition (Def.exe) versiones 18.0.0.26124 y anteriores;

EcoStruxure™ Cybersecurity Admin Expert (CAE) versiones 4.2.0 y anteriores.

## Descripción

Michael Heinz y Ruben Santamarta han reportado 2 vulnerabilidades de severidad alta en productos de Schneider Electric que, en caso de ser explotadas, podrían permitir a un atacante provocar la ejecución arbitraria de código, eludir mecanismos de autenticación, escalar privilegios y acceder de forma no autorizada a credenciales y dispositivos gestionados.

## Solución

El fabricante ha publicado actualizaciones de seguridad que corrigen las vulnerabilidades:

Actualizar IGSS Definition (Def.exe) a la versión 18.0.0.26125 o posterior;

Actualizar EcoStruxure™ Cybersecurity Admin Expert (CAE) a la versión 4.2.1 o posterior (requiere reiniciar el equipo anfitrión tras la instalación).

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-12927](https://www.cve.org/CVERecord?id=CVE-2026-12927) | Alta | No | Schneider Electric |
| [CVE-2026-14354](https://www.cve.org/CVERecord?id=CVE-2026-14354) | Alta | No | Schneider Electric |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-10).
