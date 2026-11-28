---
titulo: "Escalada de privilegios en Iperius Backup de Enter"
slug: "escalada-de-privilegios-en-iperius-backup-de-enter"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-11 00:00:00"
fecha_publicacion_iso: "2026-11-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Escalada de privilegios", "Software", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-112174"]
territorio: "Internacional"
identificador: "INCIBE-2026-854"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-en-iperius-backup-de-enter"
---


**INCIBE-CERT publicó el 11 de noviembre de 2026 el aviso INCIBE-2026-854 de importancia alta (4 sobre 5).**

## Recursos afectados

Iperius Backup, versión 8.8.3 para Windows.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a Iperius Backup de Enter, un software de copias de seguridad para Windows. La vulnerabilidad ha sido descubierta por Jonas Fernández.

A esta vulnerabilidad se le ha asignado el siguiente código, puntuación base CVSS v4.0, vector del CVSS y tipo de vulnerabilidad CWE:

[CVE-2026-112174](https://www.cve.org/CVERecord?id=CVE-2026-112174): CVSS v4.0: 9.3 | CVSS:4.0 AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H | CWE-250

## Solución

Actualizar a Iperius Backup 8.8.9. Según el fabricante, esta versión incorpora permisos restrictivos por defecto que previenen la vulnerabilidad. Al instalar el servicio, aplica dichos permisos a las carpetas de configuración e impide que los usuarios no administradores creen, modifiquen o ejecuten trabajos de copia de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-112174](https://www.cve.org/CVERecord?id=CVE-2026-112174) | Alta | No | ENTER |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-en-iperius-backup-de-enter).
