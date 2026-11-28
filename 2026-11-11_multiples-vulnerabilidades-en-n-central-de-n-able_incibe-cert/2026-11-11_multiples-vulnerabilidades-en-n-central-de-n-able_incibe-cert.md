---
titulo: "Múltiples vulnerabilidades en N-central de N-able"
slug: "multiples-vulnerabilidades-en-n-central-de-n-able"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Vulnerabilidad"]
cve: ["CVE-2026-125881", "CVE-2026-125883"]
territorio: "Internacional"
identificador: "INCIBE-2026-852"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-n-central-de-n-able"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-852 de importancia crítica (5 sobre 5).**

## Recursos afectados

Servidores N-central con versiones anteriores a 2026.4 Hotfix 2, compilación 2026.4.1.26, tanto en instalaciones locales como alojadas por N-able.

## Descripción

N-able ha publicado una actualización que corrige 7 vulnerabilidades en N-central, 2 de severidad crítica y 5 altas. Los fallos críticos podrían permitir manipular el procesamiento de esquemas XML o hacer que el servidor envíe peticiones a otros sistemas.

## Solución

En instalaciones locales, actualizar el servidor a N-central 2026.4 Hotfix 2, compilación 2026.4.1.26. Para instalaciones anteriores a 2025.4, consultar la ruta de actualización en las notas de N-able.

En instalaciones alojadas, N-able actualiza el servidor. Los clientes deben actualizar sus agentes y sondas en ambos tipos de instalación.

Actualizar primero los agentes y después las sondas. Patch Management Engine (PME) se distribuye automáticamente. Comprobar su versión antes de actualizar las sondas para conservar la comunicación y funciones como la caché local de parches.

El hotfix deshabilita temporalmente la función de control remoto integrada.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-125883](https://www.cve.org/CVERecord?id=CVE-2026-125883) | Crítica | No | N-ABLE |
| [CVE-2026-125881](https://www.cve.org/CVERecord?id=CVE-2026-125881) | Crítica | No | N-ABLE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-n-central-de-n-able).
