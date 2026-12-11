---
titulo: "Múltiples vulnerabilidades en Logger1000A de Sungrow"
slug: "multiples-vulnerabilidades-en-logger1000a-de-sungrow"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Ataque Físico", "Autenticación", "Código arbitrario", "Contraseña", "Control de acceso", "Criptografía", "Dispositivo", "Escalada de privilegios", "Integridad", "Remoto", "Sector energía", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad"]
cve: ["CVE-2026-125935", "CVE-2026-125936", "CVE-2026-125937", "CVE-2026-125938"]
territorio: "Internacional"
identificador: "INCIBE-2026-1012"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-logger1000a-de-sungrow"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1012 de importancia crítica (5 sobre 5).**

## Recursos afectados

Sungrow Logger1000A con versiones de firmware anteriores a LOGGER-SV300.001.00.P065B002.

## Descripción

Sungrow ha publicado 4 vulnerabilidades en el registrador de datos Logger1000A, 3 de severidad crítica y 1 alta según los vectores CVSS 4.0 de CISA. Un investigador anónimo informó de los fallos a esta agencia. Un atacante podría acceder sin autorización al dispositivo o tomar el control de cuentas privilegiadas. Un usuario autenticado podría instalar firmware manipulado y ejecutar código con privilegios elevados.

## Solución

Actualizar el firmware de Logger1000A a la versión LOGGER-SV300.001.00.P065B002 o posterior. Confirmar que el paquete corresponde al modelo instalado y verificar la versión del equipo tras la actualización.

Hasta completar la actualización, restringir el acceso a las interfaces de administración a los sistemas autorizados y evitar que sean accesibles desde Internet.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-125938](https://www.cve.org/CVERecord?id=CVE-2026-125938) | Crítica | No | SUNGROW |
| [CVE-2026-125936](https://www.cve.org/CVERecord?id=CVE-2026-125936) | Crítica | No | SUNGROW |
| [CVE-2026-125937](https://www.cve.org/CVERecord?id=CVE-2026-125937) | Crítica | No | SUNGROW |
| [CVE-2026-125935](https://www.cve.org/CVERecord?id=CVE-2026-125935) | Alta | No | SUNGROW |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-logger1000a-de-sungrow).
