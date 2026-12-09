---
titulo: "Múltiples vulnerabilidades en productos de Schneider Electric"
slug: "multiples-vulnerabilidades-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "PLC", "RCE", "Schneider Electric", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-111497", "CVE-2026-127148"]
territorio: "Internacional"
identificador: "INCIBE-2026-990"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-15"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-990 de importancia crítica (5 sobre 5).**

## Recursos afectados

CODESYS Control. Todas las versiones de Battery Energy Storage System (BESS), EcoStruxure Microgrid Operations – Medium (EMO-M), Modicon LMC078, M241, M251, M258/LMC058, M262 y M660, y PacDrive 3 LMC Eco, Pro y Pro2.

Brotli. CIPOptimize 25.1 y 26.1, EcoSUI WebHMI anterior a 5.1.0.0, Plant iT y Plant Integrate iT desde 9.70, Plant iT LMS desde 4.0, Pro-face GP-Pro EX desde 5.02.100 y Pro-face PS6000 / Harmony P6 solo con Windows 11.

Brotli. Todas las versiones de Easy Modicon M310, Modicon Device Manager, EcoStruxure Automation Expert Platform, Automation Expert, Machine Expert y Charging Configuration Tool, Cybersecurity Application Platform, PowerLogic Engineering Suite, Pro-face GP6000 Advanced, PSA6000 / Harmony PSA6, GPW6000 / Harmony GTW6, STW6000 / Harmony STW6 y SpaceLogic Advanced Display v3.

## Descripción

Schneider Electric ha publicado 2 vulnerabilidades de severidad crítica en componentes de CODESYS y Google Brotli integrados en sus productos. Un atacante sin autenticar podría ejecutar código en los equipos afectados, interrumpir procesos industriales o acceder a información sensible. La exposición depende del componente y del despliegue.

## Solución

Para CODESYS Control, aislar la red de control mediante cortafuegos y limitar el acceso a los puertos de programación a equipos autorizados. Revisar UDP 1740 a 1743 y TCP 11740 y 484 según el producto. Aplicar las medidas del boletín SEVD-2026-341-01. Modicon M258/LMC058 y LMC078 han alcanzado el fin de su vida útil.

Para Brotli, solicitar EcoSUI WebHMI 5.1.0.0 a soporte. En PSA6000 / Harmony PSA6 y PS6000 / Harmony P6 con Windows 11, según el alcance indicado, instalar la corrección de Microsoft para .NET.

En Machine Expert, pasar a 2.6.1 como mitigación, configurar la autenticación de Windows y revisar las cuentas. En los demás casos pendientes de corrección, segmentar la red, limitar el acceso a equipos de confianza y vigilar anomalías. Restringir los servidores web de las interfaces de operador, exigir HTTPS y validar los certificados. Limitar el acceso físico a ADv3, a su servidor y al equipo con Charging Configuration Tool. Consultar las medidas de cada modelo en el boletín SEVD-2026-342-01.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127148](https://www.cve.org/CVERecord?id=CVE-2026-127148) | Crítica | No | SCHNEIDER ELECTRIC |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-15).
