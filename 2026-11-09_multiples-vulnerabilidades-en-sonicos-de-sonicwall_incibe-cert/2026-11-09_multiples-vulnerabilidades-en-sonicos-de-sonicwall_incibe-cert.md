---
titulo: "Múltiples vulnerabilidades en SonicOS de SonicWall"
slug: "multiples-vulnerabilidades-en-sonicos-de-sonicwall"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-09 00:00:00"
fecha_publicacion_iso: "2026-11-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Vulnerabilidad"]
cve: ["CVE-2026-19868"]
territorio: "Internacional"
identificador: "INCIBE-2026-844"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sonicos-de-sonicwall"
---


**INCIBE-CERT publicó el 9 de noviembre de 2026 el aviso INCIBE-2026-844 de importancia alta (4 sobre 5).**

## Recursos afectados

Gen 7. SonicOS 7.3.3-7015 y versiones anteriores en los siguientes modelos:TZ 270, TZ 270W, TZ 370, TZ 370W, TZ 470, TZ 470W, TZ 570, TZ 570W, TZ 570P y TZ 670.

NSa 2700, NSa 3700, NSa 4700, NSa 5700 y NSa 6700.

NSsp 10700, NSsp 11700, NSsp 13700 y NSsp 15700.

NSv 270, NSv 470 y NSv 870.

Gen 8. SonicOS 8.2.2-8015 y versiones anteriores en los siguientes modelos:TZ 80, TZ 280, TZ 280W, TZ 380, TZ 380W, TZ 480, TZ 580 y TZ 680.

NSa 2800, NSa 3800, NSa 4800 y NSa 5800.

NSv XS, NSv S, NSv M y NSv L.

[CVE-2026-19868](https://www.cve.org/CVERecord?id=CVE-2026-19868) afecta al servicio SSL VPN cuando SAML está habilitado para el inicio de sesión.

## Descripción

Ryan Harris, de The Electronic Office, ha informado sobre una vulnerabilidad de severidad alta que permite omitir controles de autenticación en la SSL VPN de SonicOS. La vulnerabilidad, identificada como [CVE-2026-19868](https://www.cve.org/CVERecord?id=CVE-2026-19868), se está explotando activamente. El boletín de SonicWall recoge siete vulnerabilidades, cuatro altas y tres medias.

## Solución

Actualizar SonicOS cuanto antes a la versión corregida de la generación correspondiente:

Gen 7: 7.3.4-7013 o posterior.

Gen 8: 8.2.3-8015 o posterior.

Consultar el boletín de SonicWall para comprobar la versión aplicable a cada modelo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-19868](https://www.cve.org/CVERecord?id=CVE-2026-19868) | Alta | Si | SONICWALL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-sonicos-de-sonicwall).
