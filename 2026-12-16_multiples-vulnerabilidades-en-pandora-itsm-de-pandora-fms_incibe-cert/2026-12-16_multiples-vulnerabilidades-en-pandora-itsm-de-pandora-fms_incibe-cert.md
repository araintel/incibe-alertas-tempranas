---
titulo: "Múltiples vulnerabilidades en Pandora ITSM de Pandora FMS"
slug: "multiples-vulnerabilidades-en-pandora-itsm-de-pandora-fms"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Intercambio de archivos", "RCE", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-107109", "CVE-2026-107111", "CVE-2026-75788", "CVE-2026-75789"]
territorio: "Internacional"
identificador: "INCIBE-2026-1031"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-pandora-itsm-de-pandora-fms"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1031 de importancia crítica (5 sobre 5).**

## Recursos afectados

Pandora ITSM, versión 5.0.109-260603.

## Descripción

El investigador h00die.gr3y ha informado sobre 4 vulnerabilidades de severidad crítica en Pandora ITSM. Un atacante sin autenticar podría acceder a funciones protegidas, leer o alterar conversaciones y suplantar a sus autores. En servidores que permitan ejecutar los archivos cargados, también podría ejecutar código arbitrario.

## Solución

Actualizar Pandora ITSM a la versión 111 o a una posterior.

Realizar una copia de seguridad de la base de datos y de los archivos de la instalación.

Acceder con permisos de administración a Warp update y seleccionar Update online. Si el servidor carece de conexión, utilizar Update offline con el paquete oficial. Seguir la guía de actualización de Pandora ITSM.

Comprobar que la actualización ha finalizado correctamente en Warp journal y verificar que la versión instalada sea la 111 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-75788](https://www.cve.org/CVERecord?id=CVE-2026-75788) | Crítica | No | PANDORA FMS |
| [CVE-2026-75789](https://www.cve.org/CVERecord?id=CVE-2026-75789) | Crítica | No | PANDORA FMS |
| [CVE-2026-107109](https://www.cve.org/CVERecord?id=CVE-2026-107109) | Crítica | No | PANDORA FMS |
| [CVE-2026-107111](https://www.cve.org/CVERecord?id=CVE-2026-107111) | Crítica | No | PANDORA FMS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-pandora-itsm-de-pandora-fms).
