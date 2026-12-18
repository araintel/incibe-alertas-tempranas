---
titulo: "Desbordamiento de búfer en CI Server de Yokogawa"
slug: "desbordamiento-de-bufer-en-ci-server-de-yokogawa"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Navegador", "RCE", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-1054"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-ci-server-de-yokogawa"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1054 de importancia crítica (5 sobre 5).**

## Recursos afectados

Yokogawa Collaborative Information Server (CI Server) R1.05.00, cuando se utiliza el componente Web Browser.

## Descripción

Yokogawa ha publicado información sobre 1 vulnerabilidad de severidad crítica en el descodificador Brotli que utiliza CI Server. Si el componente Web Browser recibiera datos comprimidos manipulados desde un sitio web, un atacante remoto podría provocar el cierre de la aplicación, obtener información sensible o llegar a ejecutar código arbitrario.

## Solución

Hasta que Yokogawa publique una corrección, utilizar el componente Web Browser únicamente para acceder a sitios web de confianza. Revisar los destinos configurados en CI Server y restringir la navegación a los necesarios para la operación.

Comprobar la disponibilidad de nuevas medidas en el boletín YSAR-26-0005 y contactar con el soporte de Yokogawa para su aplicación en el sistema.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | YOKOGAWA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-ci-server-de-yokogawa).
