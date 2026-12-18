---
titulo: "Corrupción de memoria en Node.js"
slug: "corrupcion-de-memoria-en-node-js"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "RCE", "Remoto", "Software", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-143945"]
territorio: "Internacional"
identificador: "INCIBE-2026-1050"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/corrupcion-de-memoria-en-nodejs"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1050 de importancia crítica (5 sobre 5).**

## Recursos afectados

Node.js 26.x, hasta 26.15.0 inclusive.

Node.js 27 en fase alfa, hasta 27.0.0-alpha.0.3.0 inclusive.

Las ramas 22 y 24 no están afectadas.

## Descripción

Tyler Nighswander, en colaboración con Claude y Anthropic Research, ha informado sobre 1 vulnerabilidad de severidad crítica en la función JSON.parse() del motor V8 integrado en Node.js. Un atacante remoto sin autenticar que pudiera enviar datos JSON a la aplicación podría bloquear el proceso o, en determinadas condiciones, ejecutar código arbitrario en el servidor.

## Solución

Para Node.js 26, actualizar a la versión 26.15.1 o posterior.

Para las versiones de prueba de Node.js 27, actualizar a 27.0.0-alpha.0.4.0 o posterior.

Comprobar la versión que ejecuta cada aplicación tras el despliegue. Capturar la excepción de análisis o utilizar un proxy inverso no evita la corrupción de memoria.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) | Crítica | No | NODE.JS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/corrupcion-de-memoria-en-nodejs).
