---
titulo: "Múltiples vulnerabilidades en Fabric Composer de HPE"
slug: "multiples-vulnerabilidades-en-fabric-composer-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-04 00:00:00"
fecha_publicacion_iso: "2026-11-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "HP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-95731", "CVE-2026-95732", "CVE-2026-95733"]
territorio: "Internacional"
identificador: "INCIBE-2026-830"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-fabric-composer-de-hpe"
---


**INCIBE-CERT publicó el 4 de noviembre de 2026 el aviso INCIBE-2026-830 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Networking Fabric Composer 7.4.0.

HPE Networking Fabric Composer, versiones 7.0.0 a 7.3.4.

Las versiones fuera de mantenimiento o soporte también deben considerarse potencialmente afectadas y migrar a una rama soportada.

## Descripción

HPE ha publicado 46 vulnerabilidades en HPE Networking Fabric Composer: 3 de severidad crítica, 20 altas, 18 medias y 5 bajas. Los fallos críticos podrían permitir acceder al sistema con privilegios administrativos o ejecutar código arbitrario sin autenticación.

## Solución

Actualizar HPE Networking Fabric Composer a una de las siguientes versiones, según la rama utilizada:

Rama 7.4.x: 7.4.1 o posterior.

Rama 7.3.x: 7.3.5 o posterior.

Las actualizaciones están disponibles en el portal de soporte de HPE Networking.

Además, restringir las interfaces de administración web y de línea de comandos a una VLAN dedicada o mediante reglas de cortafuegos, y registrar la actividad administrativa.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-95731](https://www.cve.org/CVERecord?id=CVE-2026-95731) | Crítica | No | HPE |
| [CVE-2026-95732](https://www.cve.org/CVERecord?id=CVE-2026-95732) | Crítica | No | HPE |
| [CVE-2026-95733](https://www.cve.org/CVERecord?id=CVE-2026-95733) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-fabric-composer-de-hpe).
