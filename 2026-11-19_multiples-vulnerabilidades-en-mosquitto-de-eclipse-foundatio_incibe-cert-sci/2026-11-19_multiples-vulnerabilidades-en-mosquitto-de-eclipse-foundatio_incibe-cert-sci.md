---
titulo: "Múltiples vulnerabilidades en Mosquitto de Eclipse Foundation"
slug: "multiples-vulnerabilidades-en-mosquitto-de-eclipse-foundation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Comunicaciones y redes", "Divulgación de información", "IIoT", "IoT", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-110486"]
territorio: "Internacional"
identificador: "INCIBE-2026-913"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-mosquitto-de-eclipse-foundation"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-913 de importancia crítica (5 sobre 5).**

## Recursos afectados

Mosquitto 2.1.0 a 2.1.2. El fallo crítico requiere un servidor MQTT con la implementación WebSocket integrada habilitada.

Mosquitto 2.0.0 a 2.0.22 y, para la divulgación de memoria, también 1.5 a 1.6.13. El alcance varía según el fallo.

## Descripción

Eclipse Mosquitto ha publicado 7 vulnerabilidades, 1 de severidad crítica, 1 alta, 3 medias y 2 bajas, según el proyecto. Su explotación podría permitir ejecutar código sin credenciales en el servidor MQTT, eludir la autenticación, exponer información o impedir que se envíen los mensajes que avisan de una desconexión.

## Solución

Actualizar la rama 2.1 a 2.1.4. La versión 2.1.3 ya incorpora las correcciones de seguridad, pero introdujo un fallo que rechaza contraseñas SHA-512 antiguas. Para la rama 2.0, instalar 2.0.23. Migrar las versiones 1.x afectadas a una rama corregida.

Si es preciso aplazar la actualización de 2.1, deshabilitar los servicios de escucha WebSocket o utilizar una compilación con libwebsockets para mitigar el fallo crítico.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-110486](https://www.cve.org/CVERecord?id=CVE-2026-110486) | Crítica | No | ECLIPSE FOUNDATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-mosquitto-de-eclipse-foundation).
