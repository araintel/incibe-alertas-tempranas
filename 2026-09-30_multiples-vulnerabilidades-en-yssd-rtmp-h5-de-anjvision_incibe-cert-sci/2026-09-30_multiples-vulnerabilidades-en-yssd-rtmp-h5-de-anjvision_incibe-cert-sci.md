---
titulo: "Múltiples vulnerabilidades en YSSD-RTMP-H5 de Anjvision"
slug: "multiples-vulnerabilidades-en-yssd-rtmp-h5-de-anjvision"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-30 00:00:00"
fecha_publicacion_iso: "2026-09-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["0day", "Acceso no autorizado", "Código arbitrario", "Comercio", "Contraseña", "Divulgación de información", "Inyección", "IoT", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-100291", "CVE-2026-100292", "CVE-2026-100293", "CVE-2026-100294", "CVE-2026-100296", "CVE-2026-100298", "CVE-2026-100299"]
territorio: "Internacional"
identificador: "INCIBE-2026-672"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-yssd-rtmp-h5-de-anjvision"
---


**INCIBE-CERT publicó el 30 de septiembre de 2026 el aviso INCIBE-2026-672 de importancia crítica (5 sobre 5).**

## Recursos afectados

Anjvision YSSD-RTMP-H5, versión de firmware 3.3.2.4_build_2024-12-26.

## Descripción

Andrew Lee ha informado sobre 9 vulnerabilidades: una de severidad crítica, 6 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir acceder a información sensible o cuentas de usuario, ejecutar comandos en el sistema operativo o tomar el control completo del dispositivo.

## Solución

Actualmente no existe una actualización que corrija estas vulnerabilidades. Los usuarios afectados pueden contactar con el servicio de soporte de Anjvision para solicitar información adicional.

Hasta que exista una solución, se recomienda aplicar las siguientes medidas:

reducir la exposición de los dispositivos y evitar que sean accesibles directamente desde Internet;

situar los dispositivos detrás de cortafuegos y aislarlos de las redes corporativas;

utilizar métodos seguros, como una VPN actualizada, cuando sea necesario el acceso remoto;

realizar un análisis de impacto y riesgos antes de implantar las medidas de mitigación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-100291](https://www.cve.org/CVERecord?id=CVE-2026-100291) | Crítica | No | ANJVISION |
| [CVE-2026-100292](https://www.cve.org/CVERecord?id=CVE-2026-100292) | Alta | No | ANJVISION |
| [CVE-2026-100293](https://www.cve.org/CVERecord?id=CVE-2026-100293) | Alta | No | ANJVISION |
| [CVE-2026-100294](https://www.cve.org/CVERecord?id=CVE-2026-100294) | Alta | No | ANJVISION |
| [CVE-2026-100296](https://www.cve.org/CVERecord?id=CVE-2026-100296) | Alta | No | ANJVISION |
| [CVE-2026-100298](https://www.cve.org/CVERecord?id=CVE-2026-100298) | Alta | No | ANJVISION |
| [CVE-2026-100299](https://www.cve.org/CVERecord?id=CVE-2026-100299) | Alta | No | ANJVISION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-yssd-rtmp-h5-de-anjvision).
