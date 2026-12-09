---
titulo: "Múltiples vulnerabilidades en WhatsUp Gold de Progress"
slug: "multiples-vulnerabilidades-en-whatsup-gold-de-progress"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Inyección", "RCE", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-124048"]
territorio: "Internacional"
identificador: "INCIBE-2026-998"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-whatsup-gold-de-progress"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-998 de importancia crítica (5 sobre 5).**

## Recursos afectados

WhatsUp Gold anterior a 26.1.0. El fallo de caducidad de sesiones afecta a las versiones desde 24.0.3 hasta las anteriores a 26.1.0.

## Descripción

Shinya Murakami y Dany Bach han informado sobre 2 de las 15 vulnerabilidades publicadas por Progress en WhatsUp Gold, 1 de severidad crítica, 12 altas y 2 medias. Un atacante podría ejecutar código sin autenticarse, consultar o modificar datos sin autorización, ejecutar instrucciones en el navegador de otro usuario o aprovechar sesiones que siguen abiertas.

## Solución

Actualizar WhatsUp Gold a la versión 26.1.0 o posterior según el boletín de diciembre de Progress. Comprobar la versión de cada servidor de monitorización tras la actualización.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-124048](https://www.cve.org/CVERecord?id=CVE-2026-124048) | Crítica | No | PROGRESS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-whatsup-gold-de-progress).
