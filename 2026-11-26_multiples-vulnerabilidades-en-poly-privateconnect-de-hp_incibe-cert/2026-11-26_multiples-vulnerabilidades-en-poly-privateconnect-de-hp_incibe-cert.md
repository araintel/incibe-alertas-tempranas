---
titulo: "Múltiples vulnerabilidades en Poly PrivateConnect de HP"
slug: "multiples-vulnerabilidades-en-poly-privateconnect-de-hp"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Disponibilidad", "HP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-123007", "CVE-2026-123633"]
territorio: "Internacional"
identificador: "INCIBE-2026-954"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-poly-privateconnect-de-hp"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-954 de importancia crítica (5 sobre 5).**

## Recursos afectados

Poly PrivateConnect de HP basado en Pexip Infinity que incorpore una versión vulnerable de NGINX. HP identifica la versión 42.1 como la versión corregida de Poly PrivateConnect.

## Descripción

Pexip ha informado sobre 2 vulnerabilidades de severidad crítica en el componente NGINX que utiliza Poly PrivateConnect de HP. Un atacante remoto sin autenticar podría corromper la memoria del proceso que atiende las conexiones HTTP/2, interrumpir el servicio y, bajo determinadas condiciones, ejecutar código en el sistema afectado.

## Solución

Actualizar Poly PrivateConnect a la versión 42.1 indicada por HP. Obtener la actualización en el portal de descargas de Pexip y verificar la versión instalada después del despliegue.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | HP |
| [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) | Crítica | No | HP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-poly-privateconnect-de-hp).
