---
titulo: "Uso de credenciales codificadas en SICAM FSI Manager de Siemens"
slug: "uso-de-credenciales-codificadas-en-sicam-fsi-manager-de-siemens"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Control de acceso", "Distribución Energía", "RCE", "SCADA", "Sector energía", "Siemens", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-121878"]
territorio: "Internacional"
identificador: "INCIBE-2026-1036"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-codificadas-en-sicam-fsi-manager-de-siemens"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1036 de importancia crítica (5 sobre 5).**

## Recursos afectados

SICAM FSI Manager, todas las versiones anteriores a V1.5.0. Esta aplicación integra los sensores SICAM FSI V2.0 en sistemas SCADA.

## Descripción

Siemens ha publicado 1 vulnerabilidad de severidad crítica en SICAM FSI Manager. Su explotación permitiría a un atacante remoto sin autenticar eludir el control de acceso y ejecutar código arbitrario en el equipo que aloja la aplicación.

## Solución

Actualizar SICAM FSI Manager a la versión V1.5.0 o posterior. Siemens recomienda validar la actualización antes de desplegarla y supervisar su instalación con personal cualificado.

Restringir el acceso de red a la aplicación mediante segmentación, cortafuegos y conexiones VPN.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-121878](https://www.cve.org/CVERecord?id=CVE-2026-121878) | Crítica | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-codificadas-en-sicam-fsi-manager-de-siemens).
