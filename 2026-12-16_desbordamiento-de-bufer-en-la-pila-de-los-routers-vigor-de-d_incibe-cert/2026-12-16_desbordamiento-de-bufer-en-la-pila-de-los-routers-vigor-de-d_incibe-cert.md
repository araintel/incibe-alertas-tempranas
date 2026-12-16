---
titulo: "Desbordamiento de búfer en la pila de los routers Vigor de DrayTek"
slug: "desbordamiento-de-bufer-en-la-pila-de-los-routers-vigor-de-draytek"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Desbordamiento", "DNS", "RCE", "Router", "Vulnerabilidad"]
cve: ["CVE-2026-151937"]
territorio: "Internacional"
identificador: "INCIBE-2026-1030"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-la-pila-de-los-routers-vigor-de-draytek"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1030 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los siguientes modelos de DrayTek con firmware DrayOS, incluidos los extremos indicados.

Vigor2962 y Vigor2962P, versiones desde la 3.9.3 hasta la 4.4.6.3.

Vigor3910, versión 4.4.6.3 y anteriores.

Vigor3912 y Vigor3912S, versiones desde la 4.3.5.1 hasta la 4.4.6.3.

## Descripción

El investigador eqqie ha informado sobre 1 vulnerabilidad de severidad crítica en el procesamiento de respuestas DNS de los routers Vigor de DrayTek. Un atacante remoto sin autenticar podría ejecutar código arbitrario en el dispositivo y comprometer las comunicaciones de la red.

## Solución

Actualizar con carácter prioritario el firmware a la versión 4.4.6.4 o a una posterior compatible con el modelo.

Comprobar el modelo exacto del equipo y la versión de DrayOS en la consola de administración.

Obtener el paquete específico para el modelo y la región en el portal de descargas de DrayTek. Revisar las notas de la versión y guardar una copia de la configuración.

Programar la actualización, instalar el paquete y verificar la versión activa y el funcionamiento de la conexión tras el reinicio.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-151937](https://www.cve.org/CVERecord?id=CVE-2026-151937) | Crítica | Sí | DRAYTEK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-bufer-en-la-pila-de-los-routers-vigor-de-draytek).
