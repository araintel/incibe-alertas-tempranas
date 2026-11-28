---
titulo: "Múltiples vulnerabilidades en EasyIO FG de Johnson Controls"
slug: "multiples-vulnerabilidades-en-easyio-fg-de-johnson-controls"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-07 00:00:00"
fecha_publicacion_iso: "2026-10-07T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Ataque de Fuerza Bruta", "Autenticación", "EoL", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-27872", "CVE-2026-27873"]
territorio: "Internacional"
identificador: "INCIBE-2026-708"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-easyio-fg-de-johnson-controls"
---


**INCIBE-CERT publicó el 7 de octubre de 2026 el aviso INCIBE-2026-708 de importancia alta (4 sobre 5).**

## Recursos afectados

Johnson Controls EasyIO FG, versiones de firmware 2.0b52 y anteriores.

## Descripción

Gabriele Gardois, Zachary Bushell y Lorenzo De Carli han informado sobre 2 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante obtener acceso no autorizado y comprometer por completo el dispositivo.

## Solución

EasyIO FG ha alcanzado el fin de su vida útil y de soporte. Johnson Controls no publicará una actualización, debido a que el producto dejó de fabricarse y comercializarse antes de 2019 y su código fuente ya no está disponible.

Se recomienda migrar a un producto compatible de la generación actual, como EasyIO Neo R1 Series. Hasta completar la sustitución, se deberán aplicar las siguientes medidas:

mantener los dispositivos en redes BAS/OT aisladas y sin acceso directo desde Internet;

separarlos de las redes corporativas mediante VLAN y cortafuegos;

permitir únicamente conexiones desde estaciones e IP de confianza;

deshabilitar Telnet, los servicios innecesarios y los puertos que no se utilicen;

supervisar los intentos repetidos de inicio de sesión y los accesos no autorizados;

restringir el acceso físico y la distribución de imágenes de firmware.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-27872](https://www.cve.org/CVERecord?id=CVE-2026-27872) | Alta | No | JOHNSON CONTROLS |
| [CVE-2026-27873](https://www.cve.org/CVERecord?id=CVE-2026-27873) | Alta | No | JOHNSON CONTROLS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-easyio-fg-de-johnson-controls).
