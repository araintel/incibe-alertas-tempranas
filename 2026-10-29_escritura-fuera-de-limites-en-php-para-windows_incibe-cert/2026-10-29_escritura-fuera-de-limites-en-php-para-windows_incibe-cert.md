---
titulo: "Escritura fuera de límites en PHP para Windows"
slug: "escritura-fuera-de-limites-en-php-para-windows"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-29 00:00:00"
fecha_publicacion_iso: "2026-10-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "PHP", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-808"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-php-para-windows"
---


**INCIBE-CERT publicó el 29 de octubre de 2026 el aviso INCIBE-2026-808 de importancia crítica (5 sobre 5).**

## Recursos afectados

Compilaciones de PHP para Windows que incorporen versiones vulnerables de Brotli: 1.0.3 a 1.0.9, 1.1.0 o 1.2.0.

La extensión cURL puede alcanzar el decodificador vulnerable si se habilita la descompresión automática de respuestas HTTP. Esta opción está desactivada por defecto, pero algunas aplicaciones o bibliotecas pueden activarla.

## Descripción

Khai Tran y Sylvie Mayer, de OpenAI Codex Security, han informado sobre 1 vulnerabilidad de severidad crítica en Brotli, componente incluido en PHP para Windows, que podría permitir divulgar información, provocar una denegación de servicio o ejecutar código.

## Solución

Instalar la compilación de Windows correspondiente a la rama utilizada, disponible en la página oficial de descargas:

PHP 8.5.12-1.

PHP 8.4.27-1.

PHP 8.3.36-1.

PHP 8.2.35-1.

Estos paquetes incorporan Brotli 1.2.1. El sufijo «-1» identifica la recompilación para Windows: el número de versión del intérprete PHP permanece igual.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | Si | PHP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-php-para-windows).
