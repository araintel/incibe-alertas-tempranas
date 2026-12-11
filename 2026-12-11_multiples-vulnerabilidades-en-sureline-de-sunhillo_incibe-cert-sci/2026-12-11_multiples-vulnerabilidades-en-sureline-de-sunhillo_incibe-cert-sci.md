---
titulo: "Múltiples vulnerabilidades en SureLine de Sunhillo"
slug: "multiples-vulnerabilidades-en-sureline-de-sunhillo"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Aéreo", "Autenticación", "Código arbitrario", "Configuración", "Cookies", "Divulgación de información", "Escalada de privilegios", "Inyección", "Path Traversal", "RCE", "Remoto", "Sector transporte", "Sistemas de control industrial", "Suplantación", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-105819", "CVE-2026-112350", "CVE-2026-112351", "CVE-2026-112352", "CVE-2026-119676", "CVE-2026-91031"]
territorio: "Internacional"
identificador: "INCIBE-2026-1011"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-sureline-de-sunhillo"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1011 de importancia crítica (5 sobre 5).**

## Recursos afectados

Sunhillo SureLine, todas las versiones anteriores a la 9.1.5.

## Descripción

Ian Brenner, Shannon Francis y Brian O'Hare, de FAA AIS, han informado a CISA sobre 3 de las 6 vulnerabilidades que afectan a SureLine de Sunhillo. Bruno Alvarenga, Rafael Salema, Allan Victor, Mateus Romão y Ewerton Reis han identificado las otras 3. De las 6 vulnerabilidades, 2 son de severidad crítica y 4 altas.

Un atacante remoto sin autenticar podría suplantar a usuarios con una sesión activa, leer archivos o ejecutar comandos con los máximos privilegios. Otros fallos permitirían a usuarios con acceso a las funciones de diagnóstico, soporte o configuración tomar el control del dispositivo.

## Solución

Sunhillo recomienda actualizar SureLine a la versión 9.1.5, que corrige las 6 vulnerabilidades. Para obtener asistencia con la actualización, contactar con el servicio de soporte de Sunhillo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-91031](https://www.cve.org/CVERecord?id=CVE-2026-91031) | Crítica | No | SUNHILLO |
| [CVE-2026-112352](https://www.cve.org/CVERecord?id=CVE-2026-112352) | Crítica | No | SUNHILLO |
| [CVE-2026-105819](https://www.cve.org/CVERecord?id=CVE-2026-105819) | Alta | No | SUNHILLO |
| [CVE-2026-112350](https://www.cve.org/CVERecord?id=CVE-2026-112350) | Alta | No | SUNHILLO |
| [CVE-2026-112351](https://www.cve.org/CVERecord?id=CVE-2026-112351) | Alta | No | SUNHILLO |
| [CVE-2026-119676](https://www.cve.org/CVERecord?id=CVE-2026-119676) | Alta | No | SUNHILLO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-sureline-de-sunhillo).
