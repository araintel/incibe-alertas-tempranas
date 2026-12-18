---
titulo: "Escritura fuera de límites en productos de Sprecher Automation"
slug: "escritura-fuera-de-limites-en-productos-de-sprecher-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Confidencialidad", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Java", "RCE", "Remoto", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-114938"]
territorio: "Internacional"
identificador: "INCIBE-2026-1043"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-productos-de-sprecher-automation"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1043 de importancia crítica (5 sobre 5).**

## Recursos afectados

SPRECON-E REP Server, hasta la versión 1.22 SP2 inclusive, sin la compilación corregida.

SPRECON-E REP Client, hasta la versión 1.04 SP4 inclusive, sin la compilación corregida.

El fallo se produce en la rutina acelerada de descodificación Base64 de la máquina virtual de Java en procesadores x86-64 compatibles con AVX-512-VBMI.

## Descripción

Sprecher Automation ha publicado 1 vulnerabilidad de severidad crítica en el entorno de ejecución de Java que utilizan el servidor y el cliente de SPRECON-E REP. Un atacante remoto sin autenticar podría provocar el cierre de la aplicación, acceder a datos internos o ejecutar código arbitrario con los permisos del proceso de Java.

## Solución

Actualizar SPRECON-E REP Server a 1.22 SP2, compilación 2647.2835, y reiniciar el servidor.

Actualizar SPRECON-E REP Client a 1.04 SP4, compilación 2630.418, y reiniciar el cliente.

En instalaciones antiguas o con la versión de SPRECON-E REP fijada, instalar la actualización de Java Runtime 17 o 21 facilitada por Sprecher Automation, según corresponda. Reiniciar el proceso y comprobar la versión de Java que utiliza la aplicación.

Si se aplaza la actualización, añadir el parámetro -XX:-UseBASE64Intrinsics al proceso de Java para desactivar la aceleración de Base64. Como alternativa exclusiva para x86-64, utilizar -XX:UseAVX=2. Reiniciar el servicio y comprobar los parámetros de arranque. La medida puede reducir el rendimiento.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) | Crítica | No | SPRECHER AUTOMATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-productos-de-sprecher-automation).
