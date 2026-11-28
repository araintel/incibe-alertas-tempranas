---
titulo: "Múltiples vulnerabilidades en iSquad de TOOOLS"
slug: "multiples-vulnerabilidades-en-isquad-de-toools"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-27 00:00:00"
fecha_publicacion_iso: "2026-08-27T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2026-81672", "CVE-2026-81673", "CVE-2026-81674", "CVE-2026-81675", "CVE-2026-81676", "CVE-2026-81677"]
territorio: "Internacional"
identificador: "INCIBE-2026-587"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-isquad-de-toools"
---


**INCIBE-CERT publicó el 27 de agosto de 2026 el aviso INCIBE-2026-587 de importancia crítica (5 sobre 5).**

## Recursos afectados

iSquad, versiones anteriores a la publicada el 22 de julio de 2026.

## Descripción

INCIBE ha coordinado la publicación de 6 vulnerabilidades: 4 de severidad crítica y 2 de severidad alta...

## Solución

Las vulnerabilidades han sido resueltas por el equipo de TOOOLS.

Se han reproducido los vectores de ataque reportados, confirmando que ya no son explotables ni devuelven información de error interna. Adicionalmente, se ha realizado un retest automatizado de inyección SQL sobre los endpoints afectados sin hallazgos.

Como medida adicional y proactiva, se han reforzado también la validación y el saneamiento de entrada en el módulo de comentarios de la aplicación.

iSquad es un servicio alojado y operado por Toools S.L.; las correcciones están desplegadas en todas las instancias de producción y no se requiere ninguna acción por parte de los usuarios finales.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-81672](https://www.cve.org/CVERecord?id=CVE-2026-81672) | Crítica | No | TOOOLS |
| [CVE-2026-81673](https://www.cve.org/CVERecord?id=CVE-2026-81673) | Crítica | No | TOOOLS |
| [CVE-2026-81674](https://www.cve.org/CVERecord?id=CVE-2026-81674) | Crítica | No | TOOOLS |
| [CVE-2026-81675](https://www.cve.org/CVERecord?id=CVE-2026-81675) | Crítica | No | TOOOLS |
| [CVE-2026-81676](https://www.cve.org/CVERecord?id=CVE-2026-81676) | Alta | No | TOOOLS |
| [CVE-2026-81677](https://www.cve.org/CVERecord?id=CVE-2026-81677) | Alta | No | TOOOLS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-isquad-de-toools).
