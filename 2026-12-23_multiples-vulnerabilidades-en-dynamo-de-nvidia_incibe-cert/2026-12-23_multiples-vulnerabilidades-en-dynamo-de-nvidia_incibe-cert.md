---
titulo: "Múltiples vulnerabilidades en Dynamo de NVIDIA"
slug: "multiples-vulnerabilidades-en-dynamo-de-nvidia"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-23 00:00:00"
fecha_publicacion_iso: "2026-12-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Cadena de Suministro", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Escalada de privilegios", "Integridad", "Inteligencia artificial", "Linux", "RCE", "Remoto", "Software", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-47474", "CVE-2026-67467", "CVE-2026-67470"]
territorio: "Internacional"
identificador: "INCIBE-2026-1067"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-dynamo-de-nvidia"
---


**INCIBE-CERT publicó el 23 de diciembre de 2026 el aviso INCIBE-2026-1067 de importancia crítica (5 sobre 5).**

## Recursos afectados

NVIDIA Dynamo para Linux, según la tabla de actualizaciones del fabricante:

[CVE-2026-67470](https://www.cve.org/CVERecord?id=CVE-2026-67470) (ModelExpress): versiones hasta la 1.5.0, incluida.

[CVE-2026-47474](https://www.cve.org/CVERecord?id=CVE-2026-47474): versiones hasta la 1.6.1, incluida.

Las otras 11 vulnerabilidades, incluida [CVE-2026-67467](https://www.cve.org/CVERecord?id=CVE-2026-67467): versiones hasta la 1.5.9, incluida.

## Descripción

dataisland y Faisal Thameesh han informado sobre la vulnerabilidad crítica de NVIDIA Dynamo. En total, NVIDIA ha publicado 13 vulnerabilidades, 1 de severidad crítica, 5 altas, 6 medias y 1 baja.

El fallo crítico permitiría a un atacante remoto, sin autenticar, ejecutar código, modificar datos, acceder a información sensible o interrumpir el servicio. Otros fallos podrían permitir, entre otras acciones, elevar privilegios o manipular la cadena de suministro de software.

## Solución

Actualizar NVIDIA Dynamo a la versión 1.6.2 o posterior desde el repositorio oficial. Esta versión reúne las correcciones de los 13 fallos.

Versiones mínimas que corrigen cada grupo, según el boletín de NVIDIA:

ModelExpress ([CVE-2026-67470](https://www.cve.org/CVERecord?id=CVE-2026-67470)): 1.5.1.

Deserialización de datos no fiables ([CVE-2026-67467](https://www.cve.org/CVERecord?id=CVE-2026-67467)) y otros 10 fallos: 1.6.0.

Escritura fuera de límites ([CVE-2026-47474](https://www.cve.org/CVERecord?id=CVE-2026-47474)): 1.6.2.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-67467](https://www.cve.org/CVERecord?id=CVE-2026-67467) | Crítica | No | NVIDIA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-dynamo-de-nvidia).
