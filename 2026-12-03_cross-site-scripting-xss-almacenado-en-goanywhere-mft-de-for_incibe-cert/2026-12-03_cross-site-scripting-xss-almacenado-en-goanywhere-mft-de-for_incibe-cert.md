---
titulo: "Cross-Site Scripting (XSS) almacenado en GoAnywhere MFT de Fortra"
slug: "cross-site-scripting-xss-almacenado-en-goanywhere-mft-de-fortra"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-03 00:00:00"
fecha_publicacion_iso: "2026-12-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Confidencialidad", "Integridad", "Intercambio de archivos", "Navegador", "Vulnerabilidad", "Web", "XSS"]
cve: ["CVE-2026-18543"]
territorio: "Internacional"
identificador: "INCIBE-2026-980"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/cross-site-scripting-xss-almacenado-en-goanywhere-mft-de-fortra"
---


**INCIBE-CERT publicó el 3 de diciembre de 2026 el aviso INCIBE-2026-980 de importancia crítica (5 sobre 5).**

## Recursos afectados

GoAnywhere MFT, versiones anteriores a la 7.10.3. El componente afectado es Recent Web User Logins, que muestra los accesos web recientes en el panel de administración.

## Descripción

xtromera, de Zerosploit, ha informado a Fortra sobre 1 vulnerabilidad de severidad crítica en GoAnywhere MFT, descubierta por ZeyadZonkorany y 0xkalawy, del mismo equipo. Un atacante remoto sin autenticar podría introducir contenido que se ejecutaría en el navegador de un administrador cuando este consulte el panel de accesos recientes. Esto podría exponer información o permitir acciones con los permisos de la sesión administrativa.

## Solución

Actualizar GoAnywhere MFT a la versión 7.10.3 o posterior. Fortra documenta la corrección del componente afectado en las notas de publicación de GoAnywhere MFT.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-18543](https://www.cve.org/CVERecord?id=CVE-2026-18543) | Crítica | No | FORTRA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/cross-site-scripting-xss-almacenado-en-goanywhere-mft-de-fortra).
