---
titulo: "Inyección de comandos del sistema operativo en Core Privileged Access Manager (BoKS) de Fortra"
slug: "inyeccion-de-comandos-del-sistema-operativo-en-core-privileged-access-manager-boks-de-fortra"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-16 00:00:00"
fecha_publicacion_iso: "2026-06-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Aviso", "Código arbitrario", "RCE", "Software"]
cve: ["CVE-2026-9862"]
territorio: "Internacional"
identificador: "INCIBE-2026-427"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-comandos-del-sistema-operativo-en-core-privileged-access-manager"
---


**INCIBE-CERT publicó el 16 de junio de 2026 el aviso INCIBE-2026-427 de importancia crítica (5 sobre 5).**

## Recursos afectados

boks-server 8.1.0.0 hasta 8.1.0.22;

boks-server 9.0.0.0 hasta 9.0.0.4.

## Descripción

Fortra ha publicado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir la ejecución de código arbitrario, afectando a la confidencialidad, integridad y disponibilidad de los sistemas afectados.

## Solución

El fabricante recomienda aplicar las correcciones disponibles mediante las versionas corregidas del producto cuando estén disponibles.

Como medida de mitigación temporal, se recomienda restringir el acceso de red al servicio boks_autoregisterd, que utiliza por defecto el puerto TCP/6507, hasta que se hayan desplegado las versiones corregidas. Como alternativa, para instalaciones de boks-server 8.1 y 9.0, se puede deshabilitar el servicio modificando la configuración de boksinit en el servidor BoKS Master.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-9862](https://www.cve.org/CVERecord?id=CVE-2026-9862) | Crítica | No | Fortra |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-comandos-del-sistema-operativo-en-core-privileged-access-manager).
