---
titulo: "Múltiples vulnerabilidades en productos de HPE"
slug: "multiples-vulnerabilidades-en-productos-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-21 00:00:00"
fecha_publicacion_iso: "2026-12-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Escalada de privilegios", "Hardware", "Infraestructura TIC", "RCE", "Redes", "Remoto", "Vulnerabilidad"]
cve: ["CVE-2026-155706", "CVE-2026-97631"]
territorio: "Internacional"
identificador: "INCIBE-2026-1059"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-6"
---


**INCIBE-CERT publicó el 21 de diciembre de 2026 el aviso INCIBE-2026-1059 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Integrated Lights-Out:

iLO 5 para servidores HPE Gen10: versiones anteriores a la 3.23.

iLO 6: versiones anteriores a la 1.80.

iLO 7: versiones anteriores a la 1.27.

Para [CVE-2026-155706](https://www.cve.org/CVERecord?id=CVE-2026-155706), la ficha publicada por HPE identifica los intervalos 1.35 a 3.22 de iLO 5, 1.10 a 1.79 de iLO 6 y 1.19.00 a 1.25.02 de iLO 7, con ambos extremos incluidos.

HPE Cray EX con una versión de HFP anterior a la 26.12.0:

HPE Cray EX235a, EX254n y EX255a Accelerator Blade.

HPE Cray EX235n Server.

HPE Cray EX420, EX425 y EX4252 Compute Blade.

NVIDIA GB200 NVL72 y GB300 NVL72 by HPE: versiones del paquete de software y firmware anteriores a la 2.0.0(a).

## Descripción

Dominique Bongard, de Google Cloud, ha informado sobre 13 vulnerabilidades en HPE Integrated Lights-Out (iLO). Alex Matrosov, de Anthropic, y Dan Holmes-Mitra, de Google, identificaron otro fallo en EDK II que afecta al arranque por red de equipos HPE. En total, los 3 boletines recogen 14 vulnerabilidades, 2 de severidad crítica, 9 altas y 3 medias.

Un atacante remoto sin autenticar podría eludir la autenticación en determinados equipos con IPMI sobre LAN habilitado o ejecutar código antes de que se cargue el sistema operativo en los equipos que arranquen por red. Otros fallos de iLO 7 podrían permitir la elevación de privilegios, la divulgación de información o la denegación de servicio.

## Solución

Buscar el producto o el paquete HFP en el Centro de soporte de HPE. En la pestaña Downloads, comprobar el historial de revisiones y descargar la última versión compatible.

HPE Integrated Lights-Out:

iLO 5: actualizar a la versión 3.23 o posterior.

iLO 6: actualizar a la versión 1.80 o posterior.

iLO 7: actualizar a la versión 1.27 o posterior. Los cambios de seguridad de la versión 1.27 impiden volver a versiones anteriores.

Mantener deshabilitada la interfaz IPMI sobre LAN cuando no se utilice. HPE indica que está deshabilitada de forma predeterminada.

HPE Cray EX:

Instalar el paquete HPE Cray EX HFP 26.12.0 y aplicar la actualización del firmware. El paquete incluye las siguientes versiones de BIOS:

EX235a: 2.4.1.

EX235n: 1.6.5.

EX254n: 2.6.6.0.

EX255a: 2.1.1.

EX420: 2.2.0.

EX425: 1.8.6.

EX4252: 2.8.0.

NVIDIA GB200 NVL72 y GB300 NVL72 by HPE:

Instalar el paquete Software and Firmware bundle v2.0.0(a) específico del modelo GB200 o GB300, según el boletín HPESBHF05206.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-155706](https://www.cve.org/CVERecord?id=CVE-2026-155706) | Crítica | No | HPE |
| [CVE-2026-97631](https://www.cve.org/CVERecord?id=CVE-2026-97631) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-6).
