---
titulo: "Múltiples vulnerabilidades en productos de Beckhoff"
slug: "multiples-vulnerabilidades-en-productos-de-beckhoff"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-01-28 00:00:00"
fecha_publicacion_iso: "2026-01-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Escalada de privilegios", "Filtración de datos", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-41726", "CVE-2025-41727", "CVE-2025-41728"]
territorio: "Internacional"
identificador: ""
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-beckhoff-0"
---


**INCIBE-CERT publicó el 28 de enero de 2026 este aviso de importancia alta (4 sobre 5).**

## Recursos afectados

Paquete tcpkg Beckhoff.Device.Manager.XAR versiones anteriores a 2.5.3;

Paquete de software MDP para TwinCAT/BSD versiones anteriores a 1.7.0.0;

Paquete de software mdp-bhf Beckhoff RT Linux(R) versiones anteriores a 0.0.5-1.

## Descripción

Diego Giubertoni de Nozomi Networks en colaboración de CERT@VDE han reportado 3 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante ejecutar código arbitrario, escalar privilegios y divulgar información confidencial.

## Solución

Se recomienda actualizar a las versiones más recientes de los componentes afectados:

Paquete tcpkg Beckhoff.Device.Manager.XAR: versión 2.5.3;

Software de diagnóstico Beckhoff IPC para Windows: versión 2.5.3;

Biblioteca MDP.dll para Windows CE 6.0 y Embedded Compact 7 en x86: versión 1.7.0.0;

Paquete de software MDP para TwinCAT/BSD: versión 1.7.0.0;

Paquete de software mdp-bhf Beckhoff RT Linux(R): versión 0.0.5-1;

Biblioteca MDP.dll para Windows CE 6.0 y Embedded Compact 7 en ARM32: versión 1.7.0.0.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-41726](https://www.cve.org/CVERecord?id=CVE-2025-41726) | Alta | No | beckhoff |
| [CVE-2025-41727](https://www.cve.org/CVERecord?id=CVE-2025-41727) | Alta | No | beckhoff |
| [CVE-2025-41728](https://www.cve.org/CVERecord?id=CVE-2025-41728) | Alta | No | beckhoff |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-beckhoff-0).
