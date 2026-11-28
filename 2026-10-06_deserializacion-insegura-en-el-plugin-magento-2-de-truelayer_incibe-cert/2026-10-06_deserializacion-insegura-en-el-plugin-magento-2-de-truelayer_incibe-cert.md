---
titulo: "Deserialización insegura en el plugin Magento 2 de TrueLayer"
slug: "deserializacion-insegura-en-el-plugin-magento-2-de-truelayer"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-06 00:00:00"
fecha_publicacion_iso: "2026-10-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "CNA", "Código arbitrario", "Explotación de Vulnerabilidades de software", "Vulnerabilidad"]
cve: ["CVE-2026-103831"]
territorio: "Internacional"
identificador: "INCIBE-2026-705"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/deserializacion-insegura-en-el-plugin-magento-2-de-truelayer"
---


**INCIBE-CERT publicó el 6 de octubre de 2026 el aviso INCIBE-2026-705 de importancia alta (4 sobre 5).**

## Recursos afectados

TrueLayer Magento 2 Plugin, versiones 2.4.0 a 2.4.2.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a Magento 2 Plugin...

## Solución

La vulnerabilidad ha sido solucionada por el equipo de TrueLayer en la versión 2.4.3 de TrueLayer Magento 2 Plugin, disponible públicamente desde el 3 de agosto de 2026.

La corrección elimina el uso de la función unserialize() en el componente Psr16CacheAdapter y adopta un mecanismo de serialización basado en JSON, siguiendo las prácticas de seguridad implementadas en el núcleo de Magento 2.

Se recomienda actualizar el complemento a la versión 2.4.3 o posterior. Asimismo, se recomienda garantizar que la infraestructura de caché utilizada por Magento no permita accesos de escritura no autorizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-103831](https://www.cve.org/CVERecord?id=CVE-2026-103831) | Alta | No | TrueLayer |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/deserializacion-insegura-en-el-plugin-magento-2-de-truelayer).
