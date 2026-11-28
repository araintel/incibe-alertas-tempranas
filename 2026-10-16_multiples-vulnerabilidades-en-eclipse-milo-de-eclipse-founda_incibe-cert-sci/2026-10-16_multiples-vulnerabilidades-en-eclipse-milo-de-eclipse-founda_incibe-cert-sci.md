---
titulo: "Múltiples vulnerabilidades en Eclipse Milo de Eclipse Foundation"
slug: "multiples-vulnerabilidades-en-eclipse-milo-de-eclipse-foundation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-16 00:00:00"
fecha_publicacion_iso: "2026-10-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Protocolo industrial", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-58080", "CVE-2026-60007", "CVE-2026-62927", "CVE-2026-63252"]
territorio: "Internacional"
identificador: "INCIBE-2026-750"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-eclipse-milo-de-eclipse-foundation"
---


**INCIBE-CERT publicó el 16 de octubre de 2026 el aviso INCIBE-2026-750 de importancia crítica (5 sobre 5).**

## Recursos afectados

Eclipse Milo, versiones:

desde la 0.6.0 hasta la 1.1.4;

algunas vulnerabilidades afectan únicamente a las versiones desde la 1.0.0 hasta la 1.1.4.

## Descripción

Abhinav Agarwal ha informado sobre 6 vulnerabilidades: una de severidad crítica, 3 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir recuperar credenciales de usuarios, suplantar identidades, ejecutar operaciones no autorizadas, eliminar elementos protegidos, acceder a información de otras sesiones o provocar una denegación de servicio (DoS).

## Solución

Actualizar Eclipse Milo a la versión 1.1.5 o posterior.

Las ramas 0.6.x no disponen de una actualización que corrija las vulnerabilidades, por lo que sus usuarios deben migrar a Eclipse Milo 1.1.5 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-60007](https://www.cve.org/CVERecord?id=CVE-2026-60007) | Crítica | No | ECLIPSE FOUNDATION |
| [CVE-2026-58080](https://www.cve.org/CVERecord?id=CVE-2026-58080) | Alta | No | ECLIPSE FOUNDATION |
| [CVE-2026-62927](https://www.cve.org/CVERecord?id=CVE-2026-62927) | Alta | No | ECLIPSE FOUNDATION |
| [CVE-2026-63252](https://www.cve.org/CVERecord?id=CVE-2026-63252) | Alta | No | ECLIPSE FOUNDATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-eclipse-milo-de-eclipse-foundation).
