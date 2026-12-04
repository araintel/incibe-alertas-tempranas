---
titulo: "Múltiples vulnerabilidades en Endpoint Security de WatchGuard"
slug: "multiples-vulnerabilidades-en-endpoint-security-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-03 00:00:00"
fecha_publicacion_iso: "2026-12-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Integridad", "RCE", "Remoto", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-138697", "CVE-2026-138715", "CVE-2026-138716", "CVE-2026-138721", "CVE-2026-138722", "CVE-2026-138723", "CVE-2026-142041"]
territorio: "Internacional"
identificador: "INCIBE-2026-979"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-endpoint-security-de-watchguard"
---


**INCIBE-CERT publicó el 3 de diciembre de 2026 el aviso INCIBE-2026-979 de importancia crítica (5 sobre 5).**

## Recursos afectados

WatchGuard Endpoint Security para Windows, versiones anteriores a la 8.00.26.00013.

## Descripción

WatchGuard ha publicado 7 vulnerabilidades de severidad crítica en Endpoint Security para Windows. Un atacante remoto sin autenticar podría ejecutar código o provocar la caída del controlador que inspecciona el tráfico de correo POP3. Otros fallos podrían interrumpir el análisis de contenido, alterar las políticas de seguridad aplicadas o afectar a la integración con el Centro de seguridad de Windows.

## Solución

Actualizar WatchGuard Endpoint Security a la versión 8.00.26.00013 o posterior en los equipos Windows afectados. Comprobar la versión instalada en los equipos tras el despliegue.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-138715](https://www.cve.org/CVERecord?id=CVE-2026-138715) | Crítica | No | WATCHGUARD |
| [CVE-2026-138697](https://www.cve.org/CVERecord?id=CVE-2026-138697) | Crítica | No | WATCHGUARD |
| [CVE-2026-138716](https://www.cve.org/CVERecord?id=CVE-2026-138716) | Crítica | No | WATCHGUARD |
| [CVE-2026-138721](https://www.cve.org/CVERecord?id=CVE-2026-138721) | Crítica | No | WATCHGUARD |
| [CVE-2026-138722](https://www.cve.org/CVERecord?id=CVE-2026-138722) | Crítica | No | WATCHGUARD |
| [CVE-2026-138723](https://www.cve.org/CVERecord?id=CVE-2026-138723) | Crítica | No | WATCHGUARD |
| [CVE-2026-142041](https://www.cve.org/CVERecord?id=CVE-2026-142041) | Crítica | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-endpoint-security-de-watchguard).
