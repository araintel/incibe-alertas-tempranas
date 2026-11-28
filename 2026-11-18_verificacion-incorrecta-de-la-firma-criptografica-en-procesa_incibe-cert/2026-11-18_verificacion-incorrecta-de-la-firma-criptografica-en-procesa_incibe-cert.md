---
titulo: "Verificación incorrecta de la firma criptográfica en procesadores Zen y Zen+ de AMD"
slug: "verificacion-incorrecta-de-la-firma-criptografica-en-procesadores-zen-y-zen-de-amd"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-18 00:00:00"
fecha_publicacion_iso: "2026-11-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Autenticación", "Autenticidad", "Código arbitrario", "Confiabilidad", "Control de acceso", "Disponibilidad", "Integridad", "Vulnerabilidad"]
cve: ["CVE-2026-74127"]
territorio: "Internacional"
identificador: "INCIBE-2026-911"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/verificacion-incorrecta-de-la-firma-criptografica-en-procesadores-zen-y-zen-de"
---


**INCIBE-CERT publicó el 18 de noviembre de 2026 el aviso INCIBE-2026-911 de importancia crítica (5 sobre 5).**

## Recursos afectados

Procesadores AMD Zeppelin de las arquitecturas Zen de primera generación (Zen 1) y Zen+. La vulnerabilidad reside en la ROM de arranque del procesador de seguridad de la plataforma (PSP).

## Descripción

Matteo Rizzo, de Google, ha informado sobre 1 vulnerabilidad de severidad crítica en la ROM de arranque del PSP de AMD. Un atacante con acceso local a la memoria flash SPI podría ejecutar firmware sin firmar con los máximos privilegios del procesador de seguridad. Esto podría exponer información, comprometer la integridad de la cadena de arranque o dejar el sistema inoperativo de forma persistente.

## Solución

AMD no prevé publicar una corrección ni una mitigación, ya que la ROM de arranque afectada es inmutable.

El fabricante recomienda evaluar en cada plataforma quién puede instalar firmware en la memoria flash SPI y por qué vías. En algunos equipos es posible actualizar esa memoria sin acceso físico. Consultar el boletín de AMD para determinar el alcance en la plataforma.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-74127](https://www.cve.org/CVERecord?id=CVE-2026-74127) | Crítica | No | AMD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/verificacion-incorrecta-de-la-firma-criptografica-en-procesadores-zen-y-zen-de).
