---
titulo: "[Actualización 09/12/2026] Uso de memoria liberada en ctrlX OS de Bosch"
slug: "actualizacion-09-12-2026-uso-de-memoria-liberada-en-ctrlx-os-de-bosch"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Linux", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-946"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-ctrlx-os-de-bosch"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-946 de importancia crítica (5 sobre 5).**

## Recursos afectados

ctrlX OS, de 1.20.0 a 1.20.27, ambas incluidas.

ctrlX OS, de 2.6.0 a 2.6.23, ambas incluidas.

ctrlX OS, de 3.6.0 a 3.6.11, ambas incluidas.

ctrlX OS, desde 4.6.0 hasta las versiones anteriores a 4.6.9.

## Descripción

Bosch ha publicado 1 vulnerabilidad de severidad crítica en el procesamiento de conexiones IPv4 de ctrlX OS. Un atacante remoto sin autenticar podría corromper la memoria del núcleo, interrumpir el funcionamiento del dispositivo industrial o, en el caso más grave, ejecutar código con privilegios del núcleo.

## Solución

Para la rama 4.6, instalar ctrlX OS 4.6.9 o una versión posterior desde el área de descargas de Bosch Rexroth. Programar la intervención, ya que el dispositivo podría necesitar un reinicio, y comprobar después la versión instalada en su gestor de paquetes.

Para las ramas 1.20, 2.6 y 3.6, Bosch está preparando correcciones. Mientras estén pendientes, desactivar IPv4 si la instalación puede funcionar con IPv6. Si la operación requiere IPv4, evaluar con el responsable de la red industrial las medidas de protección aplicables a esa instalación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | BOSC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-ctrlx-os-de-bosch).
