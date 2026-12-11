---
titulo: "Múltiples vulnerabilidades en productos de Janitza"
slug: "multiples-vulnerabilidades-en-productos-de-janitza"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Autenticación", "Código arbitrario", "Configuración", "Contraseña", "Control de acceso", "Cortafuego", "Disponibilidad", "Dispositivo", "Electricidad", "EoL", "Firma electrónica", "Integridad", "Protocolo industrial", "Remoto", "Sector energía", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad"]
cve: ["CVE-2026-94302", "CVE-2026-94303"]
territorio: "Internacional"
identificador: "INCIBE-2026-1009"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-janitza"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1009 de importancia crítica (5 sobre 5).**

## Recursos afectados

Serie UMG 500 PRO, modelos UMG 509-PRO y UMG 512-PRO, con firmware r5.030 o anterior.

Serie UMG 600 PRO, modelos UMG 604-PRO y UMG 605-PRO, con firmware r5.030 o anterior.

## Descripción

Janitza, en coordinación con CERT@VDE, ha publicado 2 vulnerabilidades de severidad crítica en los analizadores de redes eléctricas de las series UMG 500 PRO y UMG 600 PRO. Un atacante remoto sin autenticar podría modificar la configuración del equipo, interrumpir su funcionamiento o reiniciarlo. Si combinase ambos fallos, podría instalar firmware manipulado y mantener el control del dispositivo tras reiniciarlo.

## Solución

Janitza ha descatalogado los modelos afectados de ambas series y no prevé publicar una corrección. El boletín en formato CSAF recoge las siguientes medidas de mitigación.

Limitar el acceso a los servicios HTTP y Modbus a los equipos de administración de confianza. Restringir las conexiones entrantes a los puertos TCP 80, 502 y 8000 cuando estén en uso.

Situar los analizadores detrás de un cortafuegos o utilizar el que incorporan los equipos.

Cambiar las credenciales de administración de fábrica y supervisar los cambios de configuración y los reinicios inesperados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-94302](https://www.cve.org/CVERecord?id=CVE-2026-94302) | Crítica | No | JANITZA |
| [CVE-2026-94303](https://www.cve.org/CVERecord?id=CVE-2026-94303) | Crítica | No | JANITZA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-janitza).
