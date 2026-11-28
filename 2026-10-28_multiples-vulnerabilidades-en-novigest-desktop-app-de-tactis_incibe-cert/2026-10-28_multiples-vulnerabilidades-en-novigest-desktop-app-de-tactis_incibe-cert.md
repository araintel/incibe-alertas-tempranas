---
titulo: "Múltiples vulnerabilidades en NoviGest Desktop App de Tactis"
slug: "multiples-vulnerabilidades-en-novigest-desktop-app-de-tactis"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Autenticación", "CNA", "Código arbitrario", "Confidencialidad", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-112197", "CVE-2026-112198"]
territorio: "Internacional"
identificador: "INCIBE-2026-801"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-novigest-desktop-app-de-tactis"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-801 de importancia crítica (5 sobre 5).**

## Recursos afectados

NoviGest Desktop App, versión 7.4.4-292: servicio Java RMI e importación de archivos XML del módulo SAFT.

## Descripción

INCIBE ha coordinado la publicación de 2 vulnerabilidades, una de severidad crítica y otra de severidad...

## Solución

Actualizar NoviGest Desktop App a la versión 8.0.0-300, en la que el fabricante confirma la corrección de ambas vulnerabilidades.

Para [CVE-2026-112197](https://www.cve.org/CVERecord?id=CVE-2026-112197), los métodos remotos que acceden a datos requieren un token de sesión JWT validado en el servidor. Se han retirado las interfaces que exponían credenciales y permitían ejecutar SQL arbitrario, y se han reducido los privilegios de la cuenta de PostgreSQL para impedir la ejecución de programas y el acceso a archivos del servidor.

Para [CVE-2026-112198](https://www.cve.org/CVERecord?id=CVE-2026-112198), el procesamiento XML utiliza un XMLStreamReader con las DTD y las entidades externas deshabilitadas. La validación de esquemas emplea procesamiento seguro y bloquea el acceso a DTD y esquemas externos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-112197](https://www.cve.org/CVERecord?id=CVE-2026-112197) | Crítica | No | Tactic |
| [CVE-2026-112198](https://www.cve.org/CVERecord?id=CVE-2026-112198) | Alta | No | Tactic |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-novigest-desktop-app-de-tactis).
