---
titulo: "Múltiples vulnerabilidades en Integrated Lights-Out de HPE"
slug: "multiples-vulnerabilidades-en-integrated-lights-out-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Hardware", "Vulnerabilidad"]
cve: ["CVE-2026-65206"]
territorio: "Internacional"
identificador: "INCIBE-2026-740"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-integrated-lights-out-de-hpe"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-740 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Integrated Lights-Out 5 (iLO 5) para servidores HPE Gen10, versiones anteriores a la 3.22;

HPE Integrated Lights-Out 6 (iLO 6), versiones anteriores a la 1.79;

HPE Integrated Lights-Out 7 (iLO 7), versiones anteriores a la 1.25.01.

## Descripción

HD Moore, de runZero, ha informado sobre 6 vulnerabilidades: una de severidad crítica, 4 de severidad alta y una de severidad baja que, en caso de ser explotadas, podrían permitir a un atacante remoto eludir la autenticación, obtener una sesión con privilegios de administrador o provocar una denegación de servicio (DoS).

## Solución

Actualizar los productos afectados a las siguientes versiones:

HPE Integrated Lights-Out 5 (iLO 5): versión 3.22 o posterior;

HPE Integrated Lights-Out 6 (iLO 6): versión 1.79 o posterior;

HPE Integrated Lights-Out 7 (iLO 7): versión 1.25.01 o posterior.

HPE recomienda mantener deshabilitada la funcionalidad IPMI sobre LAN cuando no sea necesaria.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-65206](https://www.cve.org/CVERecord?id=CVE-2026-65206) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-integrated-lights-out-de-hpe).
