---
titulo: "Múltiples vulnerabilidades en productos de TRUMPF que utilizan Wibu CodeMeter"
slug: "multiples-vulnerabilidades-en-productos-de-trumpf-que-utilizan-wibu-codemeter"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-16 00:00:00"
fecha_publicacion_iso: "2026-09-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Aviso", "Código arbitrario", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Escalada de privilegios", "Explotación de Vulnerabilidades de software", "Vulnerabilidad"]
cve: ["CVE-2026-81572", "CVE-2026-81573", "CVE-2026-81574", "CVE-2026-81575", "CVE-2026-81576"]
territorio: "Internacional"
identificador: "INCIBE-2026-631"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-trumpf-que-utilizan-wibu-codemeter"
---


**INCIBE-CERT publicó el 16 de septiembre de 2026 el aviso INCIBE-2026-631 de importancia alta (4 sobre 5).**

## Recursos afectados

Los siguientes productos de TRUMPF se encuentran afectados al incorporar versiones vulnerables de Wibu CodeMeter Runtime:

TRUMPF License Expert: versiones anteriores a 2.4.2;

TruTops Boost: versiones anteriores a 21.04.26;

TecZone Laser: versiones anteriores a 26.7;

Oseon: versiones anteriores a 8.04.26;

TruTops Mark 3D: versiones anteriores a 6.6.2;

TruTops Cell: versiones anteriores a 2.105.4;

TruTops Weld: versiones anteriores a 10.0.133;

Programming Tube: versiones anteriores a 7.5;

TecZone Bend: versiones anteriores a 26.8;

TecZone Cut Laser: versión 26.7.

Asimismo, se encuentran afectadas las siguientes versiones de Wibu CodeMeter User Runtime Kit:

Para Windows 10: versiones 8.40f y posteriores, anteriores a 8.41a;

Para Windows 11: versiones 9.00 y posteriores, anteriores a 9.10.

## Descripción

Se han publicado 5 vulnerabilidades de severidad alta en Wibu CodeMeter Runtime para Windows, utilizado por diferentes productos de TRUMPF. En caso de ser explotadas, podrían permitir la escalada local de privilegios, la ejecución remota de comandos de configuración, la toma de control de la interfaz WebAdmin, la divulgación de información sensible y la denegación de servicio, entre otros impactos.

## Solución

Se recomienda actualizar Wibu CodeMeter Runtime a la última versión disponible:

Windows 11: CodeMeter User Runtime 9.10 o posterior;

Windows 10: CodeMeter User Runtime 8.41a o posterior.

TRUMPF incorporará estas versiones en futuras actualizaciones de sus productos afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-81572](https://www.cve.org/CVERecord?id=CVE-2026-81572) | Alta | No | Trumpf |
| [CVE-2026-81573](https://www.cve.org/CVERecord?id=CVE-2026-81573) | Alta | No | Trumpf |
| [CVE-2026-81574](https://www.cve.org/CVERecord?id=CVE-2026-81574) | Alta | No | Trumpf |
| [CVE-2026-81575](https://www.cve.org/CVERecord?id=CVE-2026-81575) | Alta | No | Trumpf |
| [CVE-2026-81576](https://www.cve.org/CVERecord?id=CVE-2026-81576) | Alta | No | Trumpf |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-trumpf-que-utilizan-wibu-codemeter).
