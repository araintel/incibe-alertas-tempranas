---
titulo: "Múltiples vulnerabilidades en HG15 de Tenda Technology Co."
slug: "multiples-vulnerabilidades-en-hg15-de-tenda-technology-co"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Autenticación", "Comunicaciones y redes", "Contraseña", "Control de acceso", "Cortafuego", "Dispositivo", "Redes", "Sistemas embebidos", "Vulnerabilidad", "Wifi"]
cve: ["CVE-2026-134905", "CVE-2026-146410"]
territorio: "Internacional"
identificador: "INCIBE-2026-1044"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-hg15-de-tenda-technology-co"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1044 de importancia crítica (5 sobre 5).**

## Recursos afectados

Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT con firmware 4.0.0-260302 o anterior.

## Descripción

Jithin Nambiar J ha informado a CISA sobre 2 vulnerabilidades en el terminal óptico HG15 de Tenda Technology Co., 1 de severidad crítica y 1 alta. Un atacante podría obtener el control administrativo del dispositivo, modificar las reglas del cortafuegos y dejar accesible el servicio Telnet con privilegios de root.

## Solución

Contactar con el servicio de soporte de Tenda para solicitar instrucciones específicas.

Retirar de Internet la interfaz de gestión y limitar su acceso a equipos de administración autorizados.

Aislar los dispositivos tras un cortafuegos independiente de la red corporativa. Si se requiere acceso remoto, utilizar una VPN actualizada.

Revisar las credenciales de fábrica y sustituir las que admita modificar el dispositivo. Verificar las reglas de filtrado y restringir el acceso a Telnet desde la red.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-134905](https://www.cve.org/CVERecord?id=CVE-2026-134905) | Crítica | No | TENDA TECHNOLOGY CO. |
| [CVE-2026-146410](https://www.cve.org/CVERecord?id=CVE-2026-146410) | Alta | No | TENDA TECHNOLOGY CO. |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-hg15-de-tenda-technology-co).
