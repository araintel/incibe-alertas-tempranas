---
titulo: "Múltiples vulnerabilidades en productos de Hikvision"
slug: "multiples-vulnerabilidades-en-productos-de-hikvision"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-785"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hikvision-1"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-785 de importancia crítica (5 sobre 5).**

## Recursos afectados

Hybrid SAN, versiones V2.3.9-8 y anteriores:

DS-A71024/48/72R.

DS-A80624/48S.

DS-A81016/24/36/48/72S.

DS-A72024/48/72R.

DS-A80316/24/36/48S.

DS-A83024S.

DS-A82024S.

DS-A82024/48D.

Cluster Storage, versiones V1.1.4 y anteriores:

DS-A71024/48R-CVS.

DS-A81016S-CVS.

DS-A72024/48/72R-CVS.

DS-A72024/48/72RH-CVS.

## Descripción

[AVISO PRELIMINAR]

Hikvision ha publicado un aviso sobre 2 vulnerabilidades críticas de PHP que afectan a Hybrid SAN y Cluster Storage y podrían permitir a un atacante remoto sin autenticación ejecutar código mediante peticiones especialmente diseñadas. La investigación continúa abierta.

## Solución

Para Hybrid SAN, instalar el paquete de mitigación enlazado en el boletín del fabricante.

Las versiones V2.3.4-2 y posteriores permiten su instalación directa; las anteriores deben actualizarse primero a V2.3.4-2.

El paquete desactiva PHP-Web por defecto y mantiene el funcionamiento del almacenamiento. La actualización de PHP continúa en validación.

Para Cluster Storage, contactar con la oficina local de Hikvision.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | Hikvision |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | Hikvision |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-hikvision-1).
