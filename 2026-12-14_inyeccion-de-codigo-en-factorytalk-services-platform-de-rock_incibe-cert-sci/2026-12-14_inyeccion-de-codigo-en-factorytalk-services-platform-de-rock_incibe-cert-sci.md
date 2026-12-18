---
titulo: "[Actualización 15/12/2026] Inyección de código en FactoryTalk Services Platform de Rockwell Automation"
slug: "actualizacion-15-12-2026-inyeccion-de-codigo-en-factorytalk-services-platform-de-rockwell-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-15 00:00:00"
fecha_publicacion_iso: "2026-12-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Infraestructura crítica", "Inyección", "Microsoft", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-142748"]
territorio: "Internacional"
identificador: "INCIBE-2026-1016"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-de-codigo-en-factorytalk-services-platform-de-rockwell-automation"
---


**INCIBE-CERT publicó el 15 de diciembre de 2026 el aviso INCIBE-2026-1016 de importancia crítica (5 sobre 5).**

## Recursos afectados

FactoryTalk Services Platform, versiones 6.60 y 17.00, cuando se haya instalado HistorianME Security Web Service o FactoryTalk System Status Portal y el sistema no disponga de la corrección de Microsoft .NET Framework.

[Actualización 15/12/2026]

Rockwell Automation amplía el alcance a los siguientes productos cuando el servidor no dispone de la corrección de .NET Framework:

FactoryTalk View SE, todas las versiones publicadas.

FactoryTalk AssetCentre, todas las versiones publicadas.

## Descripción

[Actualización 15/12/2026]

Rockwell Automation ha publicado un aviso sobre 1 vulnerabilidad de severidad crítica en Microsoft .NET Framework. Además de FactoryTalk Services Platform, el fabricante incluye ahora FactoryTalk View SE y FactoryTalk AssetCentre. Un atacante remoto sin autenticar podría ejecutar código arbitrario con los permisos del grupo de aplicaciones de Internet Information Services (IIS).

## Solución

Instalar la actualización de seguridad de Microsoft .NET Framework del 8 de diciembre de 2026 correspondiente al sistema operativo y a la versión instalada, siguiendo la tabla oficial de actualizaciones, y reiniciar el sistema.

[Actualización 15/12/2026]

La actualización de .NET Framework puede distribuirse por separado de la acumulativa de Windows. Comprobar que se haya instalado el paquete de .NET Framework correspondiente en cada servidor afectado. Para corregir esta vulnerabilidad no es necesario actualizar los productos de Rockwell Automation.

Rockwell recomienda revisar los sistemas en busca de indicios de compromiso y valorar la rotación de las claves de máquina de ASP.NET después de aplicar el parche. También aconseja limitar la exposición de los sistemas de control y protegerlos mediante cortafuegos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | ROCKWELL AUTOMATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-de-codigo-en-factorytalk-services-platform-de-rockwell-automation).
