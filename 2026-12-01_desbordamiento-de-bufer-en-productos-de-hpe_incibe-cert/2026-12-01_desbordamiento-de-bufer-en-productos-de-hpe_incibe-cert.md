---
titulo: "Desbordamiento de búfer en productos de HPE"
slug: "desbordamiento-de-bufer-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-01 00:00:00"
fecha_publicacion_iso: "2026-12-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Desbordamiento", "Disponibilidad", "Hardware", "Infraestructura TIC", "Vulnerabilidad"]
cve: ["CVE-2026-97631"]
territorio: "Internacional"
identificador: "INCIBE-2026-965"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-hpe"
---


**INCIBE-CERT publicó el 1 de diciembre de 2026 el aviso INCIBE-2026-965 de importancia crítica (5 sobre 5).**

## Recursos afectados

Están afectados los siguientes equipos HPE con una versión de BIOS anterior a la indicada para su modelo.

Gen12 y equipos asociados:

v2.00_11-13-2026 — ProLiant Compute Gen12 DL320, DL340, DL360, DL380, DL380a, DL580, EL220, EL240 y ML350. También ProLiant Compute XD230, Synergy 480 Gen12 Compute Module y Alletra Storage Server 4210.

v1.66_11-13-2026 — ProLiant Compute DL325 Gen12 y DL345 Gen12.

v1.62_11-13-2026 — ProLiant Compute DL110 Gen12.

v1.36_11-13-2026 — ProLiant Compute DL384 Gen12, según la tabla de productos afectados.

Gen11 y equipos asociados

v3.26_11-12-2026 — ProLiant Gen11 DL325, DL345, DL365 y DL385.

v3.10_11-12-2026 — ProLiant Gen11 DL110, DL320, DL360, DL380, DL380a, DL560 y ML350. También Synergy 480 Gen11 Compute Module, Compute Edge Server e930t y Alletra 4110, 4120 y 4140.

v2.60_11-12-2026 — ProLiant Gen11 DL20, ML30 y ML110.

v2.24_11-12-2026 — ProLiant DL145 Gen11.

Gen10 Plus:

v4.22_11-11-2026 — ProLiant Gen10 Plus DL325, DL325 v2, DL345, DL365, DL385, DL385 v2, XL225n 1U Node, XL645d y XL675d.

v2.72_11-11-2026 — ProLiant Gen10 Plus DL20, DL110 Telco, DL360, DL380, ML30, MicroServer v2, XL220n y XL290n. También Apollo 2000 Gen10 Plus, Apollo 4200 Gen10 Plus (ProLiant XL420 Gen10 Plus) y Synergy 480 Gen10 Plus Compute Module.

v3.78_11-11-2026 — ProLiant MicroServer Gen10 Plus. La edición v2 figura en el grupo anterior.

Gen10:

v3.82_11-11-2026 — ProLiant Gen10 DL325 y DL385.

v3.78_11-11-2026 — ProLiant Gen10 DL20 y ML30.

v3.72_11-11-2026 — ProLiant Gen10 BL460c, DL160, DL180, DL360, DL380, DL560, DL580, ML110, ML350, XL170r, XL190r, XL230k, XL270d y XL450. También Apollo 4200 Gen10 (ProLiant XL420 Gen10), Apollo 4510 Gen10 y Synergy 480 y 660 Gen10 Compute Module.

## Descripción

Alex Matrosov, de Anthropic, y Dan Holmes-Mitra, de Google, han informado sobre 1 vulnerabilidad de severidad crítica en el controlador de arranque por red PXE de TianoCore EDK II, integrado en el firmware de varios equipos de HPE. Durante el arranque por red mediante IPv4 o IPv6, un atacante remoto sin autenticar podría ejecutar código antes de que se cargara el sistema operativo o impedir que el servidor completara el arranque.

## Solución

HPE ha publicado actualizaciones de BIOS. Buscar el modelo exacto en el centro de soporte de HPE, abrir la pestaña Downloads y seleccionar el paquete de BIOS correspondiente. Consultar Revision History, aplicar la versión corregida o una posterior compatible y comprobar la versión instalada tras el reinicio.

La revisión 2 incorpora el ProLiant DL365 Gen10 Plus, cuya corrección es la v4.22_11-11-2026. Para el ProLiant Compute DL384 Gen12, la tabla específica fija el umbral en v1.36_11-13-2026, mientras que el resumen general de Gen12 enumera también la v1.20 sin asociarla a un modelo. Confirmar el paquete del DL384 en su ficha de descarga antes de instalarlo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-97631](https://www.cve.org/CVERecord?id=CVE-2026-97631) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-productos-de-hpe).
