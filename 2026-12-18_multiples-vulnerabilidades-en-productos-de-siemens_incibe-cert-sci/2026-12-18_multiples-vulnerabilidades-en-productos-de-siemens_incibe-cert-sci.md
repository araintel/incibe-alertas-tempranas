---
titulo: "Múltiples vulnerabilidades en productos de Siemens"
slug: "multiples-vulnerabilidades-en-productos-de-siemens"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Confidencialidad", "Control de acceso", "Divulgación de información", "Industria", "Inyección", "RCE", "Remoto", "SCADA", "Siemens", "Sistemas de control industrial", "Vulnerabilidad", "Web", "Windows"]
cve: ["CVE-2026-105519", "CVE-2026-142748", "CVE-2026-145705"]
territorio: "Internacional"
identificador: "INCIBE-2026-1046"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-3"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1046 de importancia crítica (5 sobre 5).**

## Recursos afectados

Productos afectados por las 3 vulnerabilidades

SIMATIC PCS 7 V9.1 y V10.0, todas las versiones.

Familia SIMATIC IPC, todas las versiones de los siguientes modelos. IPC127E, IPC227E, IPC277E, IPC227G, IPC277G, IPC277G PRO, IPC327G, IPC377G, IPC327E, IPC347E, IPC347G, IPC377E, IPC427E, IPC477E, IPC477E PRO, IPC527G, IPC547J, IPC627E, IPC627E-5, IPC647E, IPC677E, IPC847E, IPC1047E, IPC3000 SMART V2, IPC3000 SMART V3, IPC BX-21A, IPC BX-24A, IPC BX-28A, IPC BX-29A, IPC BX-32A, IPC PX-32A, IPC BX-39A, IPC PX-39A, IPC PX-39A PRO, IPC BX-53A, IPC BX-53B, IPC BX-54A, IPC BX-56A, IPC BX-59A, IPC MD-57A, IPC PX-24A, IPC PX-28A, IPC RC-543A, IPC RC-543B, IPC RC-545A, IPC RW-545A, IPC RS-545A, IPC RS-717A, IPC RS-828A, IPC RW-528A, IPC RW-548A, IPC RS-528A, IPC RS-548A, IPC RW-543A y IPC RW-543B.

Otros productos afectados por [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748)

COMOS Web, Siemens Unified Runtime Certification Manager, SIMATIC S7-Fail-safe Configuration Tool (S7-FCT), SIMATIC STEP 7 Safety V20, SIMATIC D7-SYS y TIA Portal Cloud Connector, todas las versiones.

Siemens WinCC Webnavigator desde V8.1. SIMATIC BRAUMAT y SIMATIC SISTAR desde V8.2 Update 5.

SIMATIC WinCC V7.5 desde SP2 Update 22 y todas las versiones de V8.0, V8.1 y V8.2.

SIMATIC WinCC Audit, Calendar Options, PerformanceMonitor y ProAgent desde V8.0. SIMATIC WinCC Datamonitor desde V8.1 y Essential Edition desde V8.2.

SIMATIC WinCC Runtime Professional V18 desde V18.0 SP1 y todas las versiones de V19, V20 y V21.

SIMATIC WinCC Unified SIQENCE desde V21.1 y SIMATIC WinCC IndustrialDataBridge desde V7.5 SP2 Update 2.

## Descripción

Siemens ha publicado 3 vulnerabilidades en componentes de Microsoft utilizados por sus productos industriales, 1 de severidad crítica y 2 altas. Un atacante remoto sin autenticar podría ejecutar código arbitrario en el servidor o acceder a información confidencial de las aplicaciones web.

## Solución

Instalar las últimas actualizaciones de seguridad de Windows y .NET mediante Windows Update en los equipos afectados. Validar su compatibilidad con el entorno industrial antes del despliegue.

Hasta aplicar los parches, restringir el acceso a las aplicaciones de Internet Information Services (IIS) a equipos y redes de confianza mediante una VPN, reglas de cortafuegos o listas de direcciones IP permitidas.

Para [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705), valorar la desactivación temporal de HTTP/2 y HTTP/3 en HTTP.sys, tras comprobar la compatibilidad con las aplicaciones.

Si pudo quedar expuesta información de configuración, investigar posibles accesos no autorizados y renovar las claves de ASP.NET, así como las credenciales de las bases de datos afectadas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | SIEMENS |
| [CVE-2026-105519](https://www.cve.org/CVERecord?id=CVE-2026-105519) | Alta | No | SIEMENS |
| [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705) | Alta | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-siemens-3).
