---
titulo: "Escritura parcial de archivos de sesión de PHP en Carbon Black App Control Server de Broadcom"
slug: "escritura-parcial-de-archivos-de-sesion-de-php-en-carbon-black-app-control-server-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-27 00:00:00"
fecha_publicacion_iso: "2026-11-27T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-126714"]
territorio: "Internacional"
identificador: "INCIBE-2026-958"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-parcial-de-archivos-de-sesion-de-php-en-carbon-black-app-control"
---


**INCIBE-CERT publicó el 27 de noviembre de 2026 el aviso INCIBE-2026-958 de importancia crítica (5 sobre 5).**

## Recursos afectados

Carbon Black App Control Server. El boletín público 39673 confirma la afectación del servidor y clasifica Carbon Black App Control Agent como no afectado.

Broadcom mantiene en investigación Content Analysis (CAS), Symantec Endpoint Detection and Response (EDR) en instalaciones locales y Symantec Endpoint Protection Manager (SEPM).

## Descripción

El investigador zplinn ha informado al proyecto PHP sobre 1 vulnerabilidad de severidad crítica, conocida como PHPAfterShell. Broadcom ha confirmado que afecta a Carbon Black App Control Server. Una escritura interrumpida podría corromper los datos de sesión y, si se cumplen determinadas condiciones en la aplicación, permitir a un atacante remoto ejecutar código con los permisos del proceso PHP.

## Solución

Actualizar Carbon Black App Control Server a la compilación del producto que incorpora la corrección de PHP. Broadcom remite al aviso específico 39845, cuyo acceso requiere una cuenta de soporte.

Para la rama PHP 8.3, el proyecto PHP identifica 8.3.37 como versión corregida. La base de conocimiento de Broadcom remite a la misma actualización del servidor e indica que incorpora PHP 8.3.37. Comprobar en el portal de soporte qué compilación de App Control Server corresponde a la instalación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-126714](https://www.cve.org/CVERecord?id=CVE-2026-126714) | Crítica | No | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-parcial-de-archivos-de-sesion-de-php-en-carbon-black-app-control).
