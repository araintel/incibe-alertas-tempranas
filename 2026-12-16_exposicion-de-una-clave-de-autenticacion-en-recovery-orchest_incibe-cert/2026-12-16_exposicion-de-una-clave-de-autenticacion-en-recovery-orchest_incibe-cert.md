---
titulo: "Exposición de una clave de autenticación en Recovery Orchestrator de Veeam"
slug: "exposicion-de-una-clave-de-autenticacion-en-recovery-orchestrator-de-veeam"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Claves de acceso", "Código arbitrario", "Copia seguridad - backup", "Escalada de privilegios", "Vulnerabilidad"]
cve: ["CVE-2026-105478"]
territorio: "Internacional"
identificador: "INCIBE-2026-1033"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/exposicion-de-una-clave-de-autenticacion-en-recovery-orchestrator-de-veeam"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1033 de importancia crítica (5 sobre 5).**

## Recursos afectados

Veeam Recovery Orchestrator, compilación 13.1.0.483 y todas las compilaciones anteriores de la versión 13. La rama 7.x y las versiones 13.1.2 y posteriores, incluida la 13.2, quedan fuera del alcance.

## Descripción

Veeam ha publicado 1 vulnerabilidad de severidad crítica que ha identificado durante pruebas internas en Veeam Recovery Orchestrator. Un usuario local con pocos privilegios podría recuperar la clave de autenticación del agente y ejecutar código arbitrario con los permisos de Veeam Backup Service.

## Solución

Actualizar Veeam Recovery Orchestrator a la versión 13.1.2 (compilación 13.1.2.25) o posterior.

Comprobar el número de compilación instalado y contrastarlo con la tabla de versiones de Veeam.

Si se utiliza la rama 13.0.x, migrar a una versión corregida. Veeam no publicará un parche específico para esa rama.

Verificar el número de compilación tras la actualización y comprobar que el servicio de orquestación funciona correctamente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-105478](https://www.cve.org/CVERecord?id=CVE-2026-105478) | Crítica | No | VEEAM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/exposicion-de-una-clave-de-autenticacion-en-recovery-orchestrator-de-veeam).
