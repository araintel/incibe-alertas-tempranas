---
titulo: "Resolución incorrecta de rutas equivalentes en Internet Information Services de Microsoft"
slug: "resolucion-incorrecta-de-rutas-equivalentes-en-internet-information-services-de-microsoft"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Aplicación", "Autenticación", "Código arbitrario", "Configuración", "Control de acceso", "Cortafuego", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Explotación", "Microsoft", "RCE", "Sistema operativo", "Vulnerabilidad", "Web", "Windows"]
cve: ["CVE-2026-105519"]
territorio: "Internacional"
identificador: "INCIBE-2026-1015"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/resolucion-incorrecta-de-rutas-equivalentes-en-internet-information-services-de"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1015 de importancia crítica (5 sobre 5).**

## Recursos afectados

La explotación requiere que la aplicación alojada en IIS utilice la autenticación mediante formularios de ASP.NET y que la configuración restrinja el acceso a un recurso protegido. Microsoft identifica las siguientes versiones de Windows con IIS.

Windows Server 2016, 2019, 2022 y 2025, incluidas las instalaciones Server Core.

Windows 10, versiones 1607 y 1809 para sistemas de 32 bits y x64, y versiones 21H2 y 22H2 para sistemas de 32 bits, x64 y ARM64.

Windows 11, versiones 24H2, 25H2, 26H1 y 26H2 para sistemas x64 y ARM64.

## Descripción

Kyle Huang y Yizhou Feng, de Microsoft, y Yangzheng Li han informado sobre 1 vulnerabilidad de severidad alta en Internet Information Services (IIS). Microsoft la califica de crítica y ha confirmado su explotación activa.

Un atacante remoto sin autenticar podría eludir las restricciones de acceso de una aplicación, consultar información sensible, utilizar funciones protegidas o provocar una denegación de servicio. Según la configuración de la aplicación, también podría ejecutar código de forma remota sin intervención del usuario.

## Solución

Microsoft recomienda priorizar los servidores IIS expuestos a Internet y los que alojan aplicaciones críticas o datos sensibles. Instalar las actualizaciones de seguridad de Windows y .NET Framework aplicables. La guía de actualizaciones de Microsoft recoge los paquetes extraordinarios del 10 de diciembre de 2026.

En Windows Server 2016 y Windows 10 1607, instalar KB5143581.

En Windows Server 2019 y Windows 10 1809, instalar KB5143582.

En Windows Server 2022, instalar KB5143584, también en equipos con Hotpatch.

En Windows Server 2025, instalar KB5143580 o KB5143588 si se utiliza Hotpatch.

En Windows 10 21H2 y 22H2, instalar KB5143583.

En Windows 11 24H2, 25H2 y 26H2, instalar KB5143579 o KB5143587 si se utiliza Hotpatch.

En Windows 11 26H1, instalar KB5143578.

Completar los reinicios que requiera el paquete y comprobar que la compilación coincide con la que figura en la guía. Si la instalación requiere reiniciar, la protección solo será efectiva tras el reinicio.

En entornos con Azure WAF, se puede aplicar la regla temporal de Microsoft para bloquear patrones de ataque conocidos durante el despliegue. Su cobertura es parcial y sigue siendo necesario instalar la actualización.

Si hay indicios de intrusión en un servidor con aplicaciones ASP.NET clásicas, investigar el incidente y comprobar si se han expuesto claves de equipo de ASP.NET u otros secretos. Sustituir las claves comprometidas según las indicaciones de Microsoft. Un atacante podría reutilizarlas incluso después de aplicar la corrección.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-105519](https://www.cve.org/CVERecord?id=CVE-2026-105519) | Alta | Sí | MICROSOFT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/resolucion-incorrecta-de-rutas-equivalentes-en-internet-information-services-de).
