---
titulo: "Uso de generador pseudoaleatorio criptográficamente débil en HFS de Rejetto"
slug: "uso-de-generador-pseudoaleatorio-criptograficamente-debil-en-hfs-de-rejetto"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-06 00:00:00"
fecha_publicacion_iso: "2026-10-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Explotación", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-61500"]
territorio: "Internacional"
identificador: "INCIBE-2026-702"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-generador-pseudoaleatorio-criptograficamente-debil-en-hfs-de-rejetto"
---


**INCIBE-CERT publicó el 6 de octubre de 2026 el aviso INCIBE-2026-702 de importancia crítica (5 sobre 5).**

## Recursos afectados

Rejetto HTTP File Server —HFS—, versiones desde la 3.0.0 hasta la 3.2.0, ambas incluidas.

## Descripción

Zach Hanley, de Horizon3.ai, ha informado sobre una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante remoto no autenticado falsificar una sesión de administrador y ejecutar código de forma remota en el servidor.

Se han detectado intentos de explotación activa de [CVE-2026-61500](https://www.cve.org/CVERecord?id=CVE-2026-61500).

## Solución

Actualizar Rejetto HFS a la versión 3.2.1 o posterior.

Debido a la explotación activa de la vulnerabilidad, se recomienda revisar los registros y los sistemas vulnerables expuestos a Internet para detectar posibles indicios de acceso no autorizado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-61500](https://www.cve.org/CVERecord?id=CVE-2026-61500) | Crítica | Sí | REJETTO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/uso-de-generador-pseudoaleatorio-criptograficamente-debil-en-hfs-de-rejetto).
