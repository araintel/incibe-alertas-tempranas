---
titulo: "Inyección SQL en VeloCloud Orchestrator de Arista"
slug: "inyeccion-sql-en-velocloud-orchestrator-de-arista"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-114625"]
territorio: "Internacional"
identificador: "INCIBE-2026-786"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-velocloud-orchestrator-de-arista"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-786 de importancia crítica (5 sobre 5).**

## Recursos afectados

VeloCloud Orchestrator On-Prem:

Rama 5.2.x: versiones anteriores a 5.2.3.18.

Rama 6.1.x: versiones anteriores a 6.1.3.10.

Rama 6.4.x: versiones anteriores a 6.4.2.12.

Las versiones fuera de soporte no han sido evaluadas. Las instancias alojadas, incluidas las dedicadas, ya están corregidas.

## Descripción

Arista ha publicado una vulnerabilidad de severidad crítica que permite a usuarios autenticados obtener privilegios de operador en VeloCloud Orchestrator. El fabricante ha confirmado su explotación activa.

## Solución

Actualizar a 5.2.3.18, 6.1.3.10 o 6.4.2.12, o versiones posteriores de la rama correspondiente.

Mientras se actualiza, restringir la administración a redes de confianza y revisar los registros de actividad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114625](https://www.cve.org/CVERecord?id=CVE-2026-114625) | Crítica | Sí | ARISTA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-velocloud-orchestrator-de-arista).
