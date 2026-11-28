---
titulo: "Asignación incorrecta de permisos en productos de Check Point"
slug: "asignacion-incorrecta-de-permisos-en-productos-de-check-point"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-17 00:00:00"
fecha_publicacion_iso: "2026-11-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Control de acceso", "Cortafuego", "Escalada de privilegios", "Explotación", "Permisos", "Sistema operativo", "Vulnerabilidad"]
cve: ["CVE-2026-123039"]
territorio: "Internacional"
identificador: "INCIBE-2026-904"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/asignacion-incorrecta-de-permisos-en-productos-de-check-point"
---


**INCIBE-CERT publicó el 17 de noviembre de 2026 el aviso INCIBE-2026-904 de importancia alta (4 sobre 5).**

## Recursos afectados

Productos de Check Point con Gaia OS en las ramas R80.30 a R82.20, según el fabricante. Se incluyen cortafuegos, pasarelas de seguridad, plataformas escalables y servidores de gestión, gestión multidominio y registros.

## Descripción

Check Point ha publicado 1 vulnerabilidad de severidad alta en el servicio DynamicCLI de Gaia OS. El...

## Solución

Instalar el Jumbo Hotfix de noviembre correspondiente a la rama en uso, o una compilación posterior que incluya la corrección.

R82.20 Take 14.

R82.10 Take 52.

R82 Take 132.

R81.20 Take 174.

En ramas fuera de soporte, migrar a una rama con corrección. Como mitigación temporal, si la operación lo permite, detener dynamic_server e impedir que se reinicie según la guía de Check Point. Revisar los indicadores de compromiso en los equipos expuestos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123039](https://www.cve.org/CVERecord?id=CVE-2026-123039) | Alta | Sí | CHECK POINT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/asignacion-incorrecta-de-permisos-en-productos-de-check-point).
