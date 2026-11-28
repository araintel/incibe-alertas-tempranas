---
titulo: "Múltiples vulnerabilidades en productos de B&R"
slug: "multiples-vulnerabilidades-en-productos-de-b-r"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-12 00:00:00"
fecha_publicacion_iso: "2026-06-12T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Aviso", "Denegación de servicio - DoS - DDoS", "Escalada de privilegios", "Explotación de Vulnerabilidades de software", "Linux", "Vulnerabilidad"]
cve: ["CVE-2026-31431", "CVE-2026-43284", "CVE-2026-43494", "CVE-2026-46300", "CVE-2026-46333"]
territorio: "Internacional"
identificador: "INCIBE-2026-418"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-br-0"
---


**INCIBE-CERT publicó el 12 de junio de 2026 el aviso INCIBE-2026-418 de importancia alta (4 sobre 5).**

## Recursos afectados

Linux for B&R, versión 12 y anteriores;

APROL versiones anteriores a APROL-AutoYaST-DVD-V4.4-010.10.260602;

X20EDS410, todas las versiones.

## Descripción

B&R ha publicado 5 vulnerabilidades de severidad alta presentes en el kernel Linux y componentes de terceros incluidos en diversos productos de la compañía. La explotación de estas vulnerabilidades podría permitir a un atacante local con privilegios bajos escalarlos en el sistema afectado hasta obtener control total del dispositivo. Adicionalmente, algunas de las vulnerabilidades podrían provocar corrupción de memoria, denegación de servicio o filtración de información sensible.

## Solución

El fabricante recomienda aplicar las actualizaciones de seguridad correspondientes en cuanto estén disponibles.

Para el producto APROL ya se dispone de la versión corregida APROL-AutoYaST-DVD-V4.4-010.10.260602.

Para el resto de productos afectados, las versiones corregidas se encuentran pendientes de publicación.

Mientras tanto, se recomienda aplicar medidas de mitigación como la restricción del acceso local al sistema, la aplicación de principios de mínimo privilegio y la deshabilitación de módulos del kernel afectados cuando sea posible sin impactar la operativa del sistema.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-31431](https://www.cve.org/CVERecord?id=CVE-2026-31431) | Alta | No | B&R |
| [CVE-2026-43284](https://www.cve.org/CVERecord?id=CVE-2026-43284) | Alta | No | B&R |
| [CVE-2026-46333](https://www.cve.org/CVERecord?id=CVE-2026-46333) | Alta | No | B&R |
| [CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300) | Alta | No | B&R |
| [CVE-2026-43494](https://www.cve.org/CVERecord?id=CVE-2026-43494) | Alta | No | B&R |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-br-0).
