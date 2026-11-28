---
titulo: "Verificación inadecuada de condiciones en EtherNetIP de CODESYS"
slug: "verificacion-inadecuada-de-condiciones-en-ethernetip-de-codesys"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-04-24 00:00:00"
fecha_publicacion_iso: "2026-04-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-35225"]
territorio: "Internacional"
identificador: ""
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/verificacion-inadecuada-de-condiciones-en-ethernetip-de-codesys"
---


**INCIBE-CERT publicó el 24 de abril de 2026 este aviso de importancia alta (4 sobre 5).**

## Recursos afectados

CODESYS EtherNetIP en todas las versiones anteriores a 4.9.0.0.

La vulnerabilidad afecta a todos los proyectos de CODESYS que incluyen una configuración de adaptador EtherNet/IP.

## Descripción

CERT@VDE en colaboración con CODESYS han publicado 1 vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante remoto, no, autenticado agotar las conexiones TCP disponibles en la pila de adaptadores EtherNet/IP, para impedir que los clientes legítimos establezcan nuevas conexiones.

## Solución

Se recomienda actualizar el producto a la versión 4.9.0.0.

[Actualización 08/01/2026]

Para que la corrección surta efecto en los proyectos CODESYS existentes, también se debe actualizar el adaptador EtherNet/IP del árbol de dispositivos a la última versión y descargar la aplicación CODESYS en el PLC.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-35225](https://www.cve.org/CVERecord?id=CVE-2026-35225) | Alta | No | CODESYS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/verificacion-inadecuada-de-condiciones-en-ethernetip-de-codesys).
