---
titulo: "Múltiples vulnerabilidades en SPRECON-NDM de Sprecher Automation"
slug: "multiples-vulnerabilidades-en-sprecon-ndm-de-sprecher-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "PHP", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-797"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-sprecon-ndm-de-sprecher-automation"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-797 de importancia crítica (5 sobre 5).**

## Recursos afectados

SPRECON-NDM cuando el componente NagVis utiliza paquetes PHP del sistema anfitrión sin corregir. El fabricante no concreta versiones de SPRECON-NDM.

## Descripción

Los investigadores lcfr-hax, sagitzadik-wiz, tomash-areion y amyb-oai han informado sobre dos vulnerabilidades críticas en PHP que podrían permitir ejecutar código de forma remota. Sprecher Automation identifica NagVis como componente afectado en SPRECON-NDM.

## Solución

Actualizar los paquetes PHP del sistema Linux anfitrión con las correcciones de la distribución.

Si no es posible, desactivar temporalmente NagVis por sitio y detener y deshabilitar PHP-FPM siguiendo el procedimiento del fabricante. Verificar que no queden procesos PHP y que las rutas /nagvis/ y /test.php respondan con 403 o 404.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | SPRECHER AUTOMATION |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | SPRECHER AUTOMATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-sprecon-ndm-de-sprecher-automation).
