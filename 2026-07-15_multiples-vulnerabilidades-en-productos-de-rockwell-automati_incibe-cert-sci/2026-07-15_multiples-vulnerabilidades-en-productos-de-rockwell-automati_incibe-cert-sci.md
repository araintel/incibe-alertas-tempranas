---
titulo: "Múltiples vulnerabilidades en productos de Rockwell Automation"
slug: "multiples-vulnerabilidades-en-productos-de-rockwell-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-15 00:00:00"
fecha_publicacion_iso: "2026-07-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Escalada de privilegios", "Path Traversal", "RCE", "Sistemas de control industrial", "Vulnerabilidad", "XSS"]
cve: ["CVE-2025-11698", "CVE-2025-12011", "CVE-2025-12012", "CVE-2026-10573", "CVE-2026-10577", "CVE-2026-10714", "CVE-2026-11917", "CVE-2026-12659", "CVE-2026-8085", "CVE-2026-8312", "CVE-2026-8313", "CVE-2026-8314", "CVE-2026-9108", "CVE-2026-9127", "CVE-2026-9128", "CVE-2026-9140", "CVE-2026-9292", "CVE-2026-9636", "CVE-2026-9653"]
territorio: "Internacional"
identificador: "INCIBE-2026-494"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-12"
---


**INCIBE-CERT publicó el 15 de julio de 2026 el aviso INCIBE-2026-494 de importancia crítica (5 sobre 5).**

## Recursos afectados

Studio 5000 Logix Designer®: V36.00 y anteriores;

ThinManager®: 13.0.0–13.0.7, 13.1.0–13.1.5, 13.2.0–13.2.4, 14.0.0–14.0.2;

CompactLogix® 5370 / ControlLogix® 5570 / Compact GuardLogix® 5370 / GuardLogix® 5570: V35.015 y anteriores;

CompactLogix® 5380/5480, ControlLogix® 5580, GuardLogix® 5580 (firmware) : V34.012/V35.011 y anteriores;

CompactLogix® 5380/5480, ControlLogix® 5580, GuardLogix® 5580 (boot firmware) : anterior a 1.072;

1756-EN2 / 1756-EN3 : V12.001 y anteriores;

1756-ENBT: V6.006;

1734 POINT I/O™ (1734-OB8) : 3.023;

1718-AENTR / 1719-AENTR : 3.011;

1715 Redundant I/O (1715-AENTR) : 3.003 y anteriores;

Arena® Simulation : V17.00.00 y anteriores;

CompactLogix® 5380, ControlLogix® 5580, GuardLogix® 5580, Compact GuardLogix® 5380 : V36-37;

1756-EN4TR : V6.001 / V7.001;

FactoryTalk® DataMosaix™ Private Cloud : 8.02 y anteriores;

FactoryTalk® Services Platform (FTSP) : 6.60;

Flex 5000® Adapter (5094-AENTR y variantes) : v6.011.

## Descripción

Rockwell Automation ha publicado 19 vulnerabilidades: 1 de severidad crítica, 15 altas y 3 medias. Su explotación podría permitir a un atacante ejecutar código arbitrario, provocar condiciones de denegación de servicio, suplantar usuarios autenticados o inyectar código malicioso, entre otros impactos.

## Solución

Rockwell Automation ha publicado versiones corregidas para la mayoría de los productos afectados:

Actualizar Studio 5000 Logix Designer® a V37.00, 36.01, 35.02, 34.04, 33.04 o 32.05 según la línea de versión en uso;

Actualizar ThinManager® a 13.0.8, 13.1.6, 13.2.5 o 14.0.3;

Actualizar el firmware de CompactLogix®/ControlLogix®/GuardLogix® a las versiones corregidas indicadas en la tabla de recursos afectados;

Actualizar los módulos de comunicación 1756-EN2/EN3 a V12.002 (los 1756-ENBT, al estar descatalogados, no recibirán parche; se recomienda su sustitución);

Migrar el módulo 1734-OB8 al modelo 5034-OB8, dado que no se prevé corrección;

Actualizar 1718/1719-AENTR a versión 3.012;

Actualizar 1715-AENTR a versión 3.011;

Actualizar Arena® a V17.00.01;

Actualizar CompactLogix® 5380/ControlLogix® 5580/1756-EN4TR a V38.011/V8.001 respectivamente;

Actualizar FactoryTalk® DataMosaix™ Private Cloud a la versión 8.03;

Aplicar el parche RAID 1158263 (o el Patch Roll-up de febrero de 2026) en FactoryTalk® Services Platform;

Actualizar los adaptadores Flex 5000® a v6.012.

En todos los casos en los que no exista parche disponible, o de forma complementaria, se recomienda aplicar las medidas de buenas prácticas de seguridad de Rockwell Automation, entre ellas minimizar la exposición de los sistemas de control a redes no confiables, aislarlos mediante cortafuegos y, si se requiere acceso remoto, emplear VPN actualizadas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-10577](https://www.cve.org/CVERecord?id=CVE-2026-10577) | Crítica | No | Rockwell Automation |
| [CVE-2026-9127](https://www.cve.org/CVERecord?id=CVE-2026-9127) | Alta | No | Rockwell Automation |
| [CVE-2026-9128](https://www.cve.org/CVERecord?id=CVE-2026-9128) | Alta | No | Rockwell Automation |
| [CVE-2026-11917](https://www.cve.org/CVERecord?id=CVE-2026-11917) | Alta | No | Rockwell Automation |
| [CVE-2025-12011](https://www.cve.org/CVERecord?id=CVE-2025-12011) | Alta | No | Rockwell Automation |
| [CVE-2025-12012](https://www.cve.org/CVERecord?id=CVE-2025-12012) | Alta | No | Rockwell Automation |
| [CVE-2025-11698](https://www.cve.org/CVERecord?id=CVE-2025-11698) | Alta | No | Rockwell Automation |
| [CVE-2026-9653](https://www.cve.org/CVERecord?id=CVE-2026-9653) | Alta | No | Rockwell Automation |
| [CVE-2026-10573](https://www.cve.org/CVERecord?id=CVE-2026-10573) | Alta | No | Rockwell Automation |
| [CVE-2026-9140](https://www.cve.org/CVERecord?id=CVE-2026-9140) | Alta | No | Rockwell Automation |
| [CVE-2026-8085](https://www.cve.org/CVERecord?id=CVE-2026-8085) | Alta | No | Rockwell Automation |
| [CVE-2026-8312](https://www.cve.org/CVERecord?id=CVE-2026-8312) | Alta | No | Rockwell Automation |
| [CVE-2026-8313](https://www.cve.org/CVERecord?id=CVE-2026-8313) | Alta | No | Rockwell Automation |
| [CVE-2026-8314](https://www.cve.org/CVERecord?id=CVE-2026-8314) | Alta | No | Rockwell Automation |
| [CVE-2026-12659](https://www.cve.org/CVERecord?id=CVE-2026-12659) | Alta | No | Rockwell Automation |
| [CVE-2026-10714](https://www.cve.org/CVERecord?id=CVE-2026-10714) | Alta | No | Rockwell Automation |
| [CVE-2026-9292](https://www.cve.org/CVERecord?id=CVE-2026-9292) | Media | No | Rockwell Automation |
| [CVE-2026-9108](https://www.cve.org/CVERecord?id=CVE-2026-9108) | Media | No | Rockwell Automation |
| [CVE-2026-9636](https://www.cve.org/CVERecord?id=CVE-2026-9636) | Media | No | Rockwell Automation |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-rockwell-12).
