---
titulo: "Path Traversal en Mint Workbench I de ABB"
slug: "path-traversal-en-mint-workbench-i-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-30 00:00:00"
fecha_publicacion_iso: "2026-09-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Divulgación de información", "EoL", "Path Traversal", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-19438"]
territorio: "Internacional"
identificador: "INCIBE-2026-678"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/path-traversal-en-mint-workbench-i-de-abb"
---


**INCIBE-CERT publicó el 30 de septiembre de 2026 el aviso INCIBE-2026-678 de importancia alta (4 sobre 5).**

## Recursos afectados

ABB Mint Workbench I, versión 5876 y anteriores.

## Descripción

Sandeep Vatada ha informado sobre una vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante local leer de forma arbitraria archivos del sistema y acceder a información confidencial.

## Solución

ABB no publicará una actualización para corregir esta vulnerabilidad, ya que Mint Workbench I llegará al final de su vida útil fuera de China a finales de 2026 y en China a finales de 2027.

El fabricante recomienda aplicar las siguientes medidas:

deshabilitar el servicio MWI HTTP cuando no se utilice;

restringir el acceso físico al equipo únicamente al personal autorizado;

evitar almacenar información sensible o confidencial en los equipos que ejecuten el servicio MWI HTTP;

habilitar el Control de cuentas de usuario (UAC) para impedir intentos de elevación de privilegios no autorizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-19438](https://www.cve.org/CVERecord?id=CVE-2026-19438) | Alta | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/path-traversal-en-mint-workbench-i-de-abb).
