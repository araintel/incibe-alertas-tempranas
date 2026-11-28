---
titulo: "Validación incorrecta de datos de entrada en VeloCloud Orchestrator de Arista"
slug: "validacion-incorrecta-de-datos-de-entrada-en-velocloud-orchestrator-de-arista"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-23 00:00:00"
fecha_publicacion_iso: "2026-09-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-93952"]
territorio: "Internacional"
identificador: "INCIBE-2026-656"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-de-datos-de-entrada-en-velocloud-orchestrator-de-arista"
---


**INCIBE-CERT publicó el 23 de septiembre de 2026 el aviso INCIBE-2026-656 de importancia crítica (5 sobre 5).**

## Recursos afectados

VeloCloud Orchestrator (VCO) on-premise, versiones:

5.2.3.15 y anteriores de la rama 5.2.x;

6.1.3.7 y anteriores de la rama 6.1.x;

6.4.2.7 y anteriores de la rama 6.4.x;

7.0.0.2 y anteriores de la rama 7.0.x.

## Descripción

Arista ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto acceder a funciones internas privilegiadas y comprometer la confidencialidad, integridad y disponibilidad del orquestador y de los datos que gestiona.

Arista ha confirmado la explotación activa de esta vulnerabilidad.

## Solución

Actualizar las instalaciones afectadas a las siguientes versiones:

rama 5.2.3: VCO 5.2.3.16 o posterior;

rama 6.4.2: VCO 6.4.2.8 o posterior.

En el momento de publicación del aviso, Arista todavía no había publicado versiones corregidas para las ramas 6.1.x y 7.0.x. Los usuarios de estas versiones deberán consultar con el centro de asistencia técnica de Arista las opciones de actualización disponibles.

Hasta que pueda instalarse una versión corregida, se recomienda restringir el acceso a la interfaz web de VCO únicamente a redes administrativas de confianza, supervisar las conexiones procedentes de direcciones IP maliciosas conocidas y revisar cualquier actividad de red, cambio de configuración o ejecución de comandos inesperados.

Si existen indicios de compromiso, se recomienda conservar los registros y el estado del sistema antes de aplicar las medidas correctivas, renovar las credenciales y certificados, revisar la actividad administrativa y restaurar o sustituir el orquestador desde una fuente de confianza.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-93952](https://www.cve.org/CVERecord?id=CVE-2026-93952) | Crítica | Sí | ARISTA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-de-datos-de-entrada-en-velocloud-orchestrator-de-arista).
