---
titulo: "Múltiples vulnerabilidades en Dimension de WatchGuard"
slug: "multiples-vulnerabilidades-en-dimension-de-watchguard"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-20 00:00:00"
fecha_publicacion_iso: "2026-11-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Divulgación de información", "Escalada de privilegios", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-84322", "CVE-2026-86094", "CVE-2026-86130"]
territorio: "Internacional"
identificador: "INCIBE-2026-927"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-dimension-de-watchguard"
---


**INCIBE-CERT publicó el 20 de noviembre de 2026 el aviso INCIBE-2026-927 de importancia crítica (5 sobre 5).**

## Recursos afectados

WatchGuard Dimension desde la versión 2.0 hasta las versiones anteriores a 2.3.2.

## Descripción

Yukusawa18 ha informado sobre 3 vulnerabilidades de severidad crítica en WatchGuard Dimension. Simone Paganessi también ha participado en la identificación del fallo que afecta a los registros de diagnóstico.

Una de las vulnerabilidades permitiría a un atacante remoto sin credenciales ejecutar código en el servidor. Las otras 2 permitirían a un administrador con privilegios limitados suplantar a otro administrador, incluso a un superadministrador, mientras la sesión de la víctima esté activa.

## Solución

Actualizar todas las instancias afectadas de WatchGuard Dimension a la versión 2.3.2 o posterior. La versión 2.3.2 corrige las 3 vulnerabilidades.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-86130](https://www.cve.org/CVERecord?id=CVE-2026-86130) | Crítica | No | WATCHGUARD |
| [CVE-2026-86094](https://www.cve.org/CVERecord?id=CVE-2026-86094) | Crítica | No | WATCHGUARD |
| [CVE-2026-84322](https://www.cve.org/CVERecord?id=CVE-2026-84322) | Crítica | No | WATCHGUARD |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-dimension-de-watchguard).
