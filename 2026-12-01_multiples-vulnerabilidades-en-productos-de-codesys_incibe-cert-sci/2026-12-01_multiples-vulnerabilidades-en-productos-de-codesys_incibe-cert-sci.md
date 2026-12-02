---
titulo: "Múltiples vulnerabilidades en productos de CODESYS"
slug: "multiples-vulnerabilidades-en-productos-de-codesys"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-01 00:00:00"
fecha_publicacion_iso: "2026-12-01T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Integridad", "Path Traversal", "PLC", "Protocolo industrial", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-127148"]
territorio: "Internacional"
identificador: "INCIBE-2026-964"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-codesys-5"
---


**INCIBE-CERT publicó el 1 de diciembre de 2026 el aviso INCIBE-2026-964 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones desde la 3.0.0.0 incluida y anteriores a la 3.5.22.50 de los siguientes productos:

CODESYS Control RTE (SL), CODESYS Control RTE (for Beckhoff CX) SL y CODESYS Control Win (SL).

CODESYS Runtime Toolkit, CODESYS Embedded Target Visu Toolkit, CODESYS Remote Target Visu y CODESYS Safety SIL2.

CODESYS Gateway, CODESYS Edge Gateway for Windows, CODESYS HMI (SL), CODESYS OPC DA Server SL y CODESYS PLCHandler.

CODESYS Development System 3. La afectación se limita a su entorno de ejecución de simulación.

Versiones desde la 3.5.0.0 incluida y anteriores a la 4.24.0.0 de los siguientes productos:

CODESYS Control for BeagleBone SL, CODESYS Control for emPC-A/iMX6 SL, CODESYS Control for IOT2000 SL, CODESYS Control for Linux ARM SL y CODESYS Control for Linux SL.

CODESYS Control for PFC100 SL, CODESYS Control for PFC200 SL, CODESYS Control for PLCnext SL, CODESYS Control for Raspberry Pi SL y CODESYS Control for WAGO Touch Panels 600 SL.

CODESYS Virtual Control SL, CODESYS Edge Gateway for Linux y CODESYS TargetVisu for Linux SL.

## Descripción

CODESYS, en colaboración con CERT@VDE, ha informado sobre 5 vulnerabilidades: 1 de severidad crítica, 3 altas y 1 media. La vulnerabilidad crítica permitiría a un atacante remoto sin autenticar ejecutar código arbitrario en el equipo afectado. Un atacante autenticado podría, según sus privilegios y el fallo explotado, modificar la configuración de redundancia, interrumpir el control del proceso industrial, alterar puntos de interrupción de depuración o averiguar si existen determinados archivos.

## Solución

Para los productos del primer grupo, actualizar a la versión 3.5.22.50. CODESYS Development System y sus complementos pueden actualizarse con CODESYS Installer. Para el resto de los productos, consultar el área de descargas de CODESYS.

Para los productos del segundo grupo, CODESYS prevé publicar la versión 4.24.0.0 en diciembre de 2026. Instalarla cuando esté disponible para el producto concreto.

Hasta aplicar la corrección, restringir mediante cortafuegos el acceso a los servicios del protocolo de CODESYS a los equipos de confianza, segmentar la red de control y evitar la exposición directa a Internet. Si se necesita acceso remoto, utilizar una VPN con autenticación robusta. La correspondencia entre productos y versiones figura en el documento CSAF del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127148](https://www.cve.org/CVERecord?id=CVE-2026-127148) | Crítica | No | CODESYS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-codesys-5).
