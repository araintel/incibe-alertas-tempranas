---
titulo: "Múltiples vulnerabilidades en OpenSSL"
slug: "multiples-vulnerabilidades-en-openssl"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-10 00:00:00"
fecha_publicacion_iso: "2026-06-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "OpenSSL", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-34180", "CVE-2026-34181", "CVE-2026-34182", "CVE-2026-34183", "CVE-2026-35188", "CVE-2026-42764", "CVE-2026-42765", "CVE-2026-45445", "CVE-2026-45447", "CVE-2026-7383", "CVE-2026-9076"]
territorio: "Internacional"
identificador: "INCIBE-2026-412"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-openssl"
---


**INCIBE-CERT publicó el 10 de junio de 2026 el aviso INCIBE-2026-412 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones OpenSSL están afectadas:

4.0

3.6

3.5

3.4

3.0

1.1.1

1.0.2

Las versiones que carecen de soporte: 3.1, 3.2 y 3.3 no han sido analizadas y se desconoce si están afectadas por alguna de las vulnerabilidades.

## Descripción

OpenSSL ha informado de 18 vulnerabilidades nuevas, 1 de severidad crítica, 10 altas, 3 medias y 4 bajas. En caso de ser explotadas podrían provocar fallos en el proceso, corrupción del montículo o ejecución de código en remoto, entre otras acciones.

## Solución

Según la versión que disponga, actualizar el producto a alguna de las siguientes versiones:

OpenSSL 4.0: actualizar a OpenSSL 4.0.1

OpenSSL 3.6: actualizar a OpenSSL 3.6.3.

OpenSSL 3.5: actualizar a OpenSSL 3.5.7.

OpenSSL 3.4: actualizar a OpenSSL 3.4.6.

OpenSSL 3.0: actualizar a OpenSSL 3.0.21.

OpenSSL 1.1.1: actualizar a OpenSSL 1.1.1zh (únicamente para usuarios con soporte premium)

OpenSSL 1.0.2 users should upgrade to OpenSSL 1.0.2zq (únicamente para usuarios con soporte premium)

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-45447](https://www.cve.org/CVERecord?id=CVE-2026-45447) | Crítica | No | OpenSSL |
| [CVE-2026-34182](https://www.cve.org/CVERecord?id=CVE-2026-34182) | Alta | No | OpenSSL |
| [CVE-2026-34183](https://www.cve.org/CVERecord?id=CVE-2026-34183) | Alta | No | OpenSSL |
| [CVE-2026-35188](https://www.cve.org/CVERecord?id=CVE-2026-35188) | Alta | No | OpenSSL |
| [CVE-2026-42764](https://www.cve.org/CVERecord?id=CVE-2026-42764) | Alta | No | OpenSSL |
| [CVE-2026-45445](https://www.cve.org/CVERecord?id=CVE-2026-45445) | Alta | No | OpenSSL |
| [CVE-2026-7383](https://www.cve.org/CVERecord?id=CVE-2026-7383) | Alta | No | OpenSSL |
| [CVE-2026-9076](https://www.cve.org/CVERecord?id=CVE-2026-9076) | Alta | No | OpenSSL |
| [CVE-2026-34180](https://www.cve.org/CVERecord?id=CVE-2026-34180) | Alta | No | OpenSSL |
| [CVE-2026-34181](https://www.cve.org/CVERecord?id=CVE-2026-34181) | Alta | No | OpenSSL |
| [CVE-2026-42765](https://www.cve.org/CVERecord?id=CVE-2026-42765) | Alta | No | OpenSSL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-openssl).
