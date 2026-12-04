---
titulo: "Múltiples vulnerabilidades en productos de MB connect line"
slug: "multiples-vulnerabilidades-en-productos-de-mb-connect-line"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-03 00:00:00"
fecha_publicacion_iso: "2026-12-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Configuración", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "Path Traversal", "RCE", "Routers", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-60047", "CVE-2026-60048", "CVE-2026-60049", "CVE-2026-60051", "CVE-2026-60052"]
territorio: "Internacional"
identificador: "INCIBE-2026-977"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mb-connect-line-5"
---


**INCIBE-CERT publicó el 3 de diciembre de 2026 el aviso INCIBE-2026-977 de importancia crítica (5 sobre 5).**

## Recursos afectados

mbNET y mbNET.rokey, con firmware desde la versión 6.0.0 hasta las anteriores a la 9.0.0.

mbNET.mini, con firmware desde la versión 3.0.0 hasta las anteriores a la 3.0.4.

## Descripción

MB connect line en coordinación con CERT@VDE, ha publicado 6 vulnerabilidades en los routers industriales de MB connect line, 1 de severidad crítica, 4 altas y 1 media. La vulnerabilidad crítica permitiría a un atacante remoto sin autenticar modificar la configuración del equipo. Los demás fallos podrían permitir la ejecución de código, la lectura o escritura de archivos con privilegios elevados, o el reinicio del equipo mediante la sesión de un usuario.

## Solución

mbNET y mbNET.rokey. Actualizar el firmware a la versión 9.0.0. El resumen del boletín menciona la 8.4.5, que está dentro del intervalo afectado. La recomendación individual para cada una de las seis vulnerabilidades identifica la 9.0.0 como la versión corregida.

mbNET.mini. Actualizar el firmware a la versión 3.0.4.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-60051](https://www.cve.org/CVERecord?id=CVE-2026-60051) | Crítica | No | MB connect line |
| [CVE-2026-60047](https://www.cve.org/CVERecord?id=CVE-2026-60047) | Alta | No | MB connect line |
| [CVE-2026-60048](https://www.cve.org/CVERecord?id=CVE-2026-60048) | Alta | No | MB connect line |
| [CVE-2026-60049](https://www.cve.org/CVERecord?id=CVE-2026-60049) | Alta | No | MB connect line |
| [CVE-2026-60052](https://www.cve.org/CVERecord?id=CVE-2026-60052) | Alta | No | MB connect line |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-mb-connect-line-5).
