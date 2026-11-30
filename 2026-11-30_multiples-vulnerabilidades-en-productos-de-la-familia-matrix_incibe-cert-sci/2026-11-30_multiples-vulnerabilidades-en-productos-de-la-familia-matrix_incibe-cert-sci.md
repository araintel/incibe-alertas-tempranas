---
titulo: "Múltiples vulnerabilidades en productos de la familia MATRIX de Bosch"
slug: "multiples-vulnerabilidades-en-productos-de-la-familia-matrix-de-bosch"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-30 00:00:00"
fecha_publicacion_iso: "2026-11-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Certificado", "Código arbitrario", "Confidencialidad", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Integridad", "Java", "RCE", "Remoto", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-114820", "CVE-2026-91403"]
territorio: "Internacional"
identificador: "INCIBE-2026-960"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-la-familia-matrix-de-bosch"
---


**INCIBE-CERT publicó el 30 de noviembre de 2026 el aviso INCIBE-2026-960 de importancia crítica (5 sobre 5).**

## Recursos afectados

Bosch MATRIX Software 2000 EMA.

Bosch MATRIX Software 3000.

Bosch MATRIX Software 5000.

Bosch MATRIX Zeitwirtschaft für 50 MA.

Bosch MATRIX Zeitwirtschaft für 100 MA.

Para los fallos de certificados, están afectadas las versiones anteriores a 4.6, la rama 4.6 anterior a 4.6.8 y la rama 4.7 anterior a 4.7.5.

Para Java4Shell, están afectadas las versiones anteriores a 4.6 y las ramas 4.6, 4.7 y 4.8 anteriores a 4.6.8, 4.7.6 y 4.8.2, respectivamente. En este caso, la exposición requiere que el servidor utilice un procesador x86-64 compatible con AVX-512 VBMI.

## Descripción

Bosch ha publicado 2 boletines sobre 3 vulnerabilidades: 2 de severidad crítica que afectan a la confianza en certificados digitales y 1 de severidad alta (Java4Shell) que afecta al procesamiento de datos Base64 en determinados procesadores. Un atacante podría suplantar al servidor con el que se comunica MATRIX e interceptar, modificar datos transmitidos mediante TLS, interrumpir el servicio, exponer información de la memoria o permitir la ejecución remota de código.

## Solución

Para cubrir los dos boletines mediante una sola actualización, instalar la versión 4.6.8, 4.7.6 o 4.8.2 de MATRIX, o una posterior de la rama correspondiente. En la rama 4.7, la versión 4.7.5 ya corrige el problema de certificados. La corrección de Java4Shell se incorpora en 4.7.6.

Para MATRIX 4.5 y anteriores, o cuando se precise una corrección inmediata, Bosch facilita dos herramientas independientes:

matrix-emudhra-fix_windows-x64.exe corrige el almacén de certificados de Java.

matrix-java4shell-fix_windows-x64.exe aplica el cambio de configuración que mitiga Java4Shell.

Solicitar las herramientas o el paquete de actualización a la línea de soporte ZuKo, cuyos datos de contacto están disponibles en MATRIX. Cada herramienta detiene el servicio y lo reinicia automáticamente. Mientras se aplica la corrección, Bosch recomienda aislar el servidor en un segmento de red de confianza y limitar las conexiones entrantes y salientes a los sistemas necesarios.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | BOSCH |
| [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820) | Crítica | No | BOSCH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-la-familia-matrix-de-bosch).
