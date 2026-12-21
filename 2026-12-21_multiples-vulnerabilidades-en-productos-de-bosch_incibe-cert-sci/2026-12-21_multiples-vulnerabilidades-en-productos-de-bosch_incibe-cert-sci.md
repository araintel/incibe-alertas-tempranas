---
titulo: "Múltiples vulnerabilidades en productos de Bosch"
slug: "multiples-vulnerabilidades-en-productos-de-bosch"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-21 00:00:00"
fecha_publicacion_iso: "2026-12-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Control de acceso", "Cortafuego", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Dispositivo", "Divulgación de información", "IoT", "Librerías de Software", "Linux", "RCE", "Redes", "Remoto", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-111497", "CVE-2026-84854", "CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-1056"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-bosch-3"
---


**INCIBE-CERT publicó el 21 de diciembre de 2026 el aviso INCIBE-2026-1056 de importancia crítica (5 sobre 5).**

## Recursos afectados

Bosch BIS 360, basado en Advancis WinGuard X5:

BIS 360 Lite Grundpaket (QMG-B360LIT-BASE).

BIS 360 Plus Grundpaket (QMG-B360PLU-BASE).

BIS 360 Professional (QMG-B360PRO-BASE).

En estas ediciones, la exposición depende de los componentes instalados:

.NET 8 y 10, ASP.NET Core 8 y 10 o Node.js: cualquier versión de BIS 360 que conserve una extensión con el descodificador Brotli vulnerable. WinGuard X5 incluye estas extensiones desde la compilación 6.0 e incorpora las versiones corregidas desde la 7.5.

WibuKey para Windows: versiones anteriores a la 6.72. Las instalaciones que solo utilizan CodeMeter quedan fuera del alcance de este fallo.

Cámaras IP IQSIGHT y Bosch de las familias AUTODOME, DINION, FLEXIDOME y MIC, según la plataforma y la versión de firmware:

CPP4: todas las versiones. La plataforma ha llegado al fin del servicio.

CPP6, CPP7 y CPP7.3: versiones anteriores a la 7.95.0019.

CPP13: versiones anteriores a la 8.94.0064.

CPP14.1: versiones anteriores a la 9.11.0031.

CPP14.2 y CPP14.3: versiones anteriores a la 9.85.0010 en la rama 9 o a la 11.03.0124 en la rama 11.

CPP15 y CPP16: versiones anteriores a la 11.03.0124.

Consultar el anexo de IQSIGHT para identificar la plataforma de cada modelo. El conjunto de vulnerabilidades varía según la plataforma.

## Descripción

Daniel Hulliger, de armasuisse CYD Campus, y Jincheng Wang, de la Universidad de Correos y Telecomunicaciones de Nankín, han informado sobre varias vulnerabilidades en cámaras IP de IQSIGHT y Bosch. Los 2 boletines de Bosch recogen 29 vulnerabilidades, 27 en cámaras y 2 en componentes de BIS 360. De las 3 que ya cuentan con una valoración individual, 2 son de severidad crítica y 1 alta. La valoración de las 26 restantes es provisional.

Un atacante remoto sin autenticar podría ejecutar código con privilegios de root en determinadas cámaras. En BIS 360, un atacante remoto podría acceder a información de la memoria, interrumpir el servicio o ejecutar código arbitrario. Un usuario local autenticado también podría provocar un fallo del sistema si estuviera instalado el controlador WibuKey vulnerable.

## Solución

BIS 360:

Utilizar BIS 360 UpdateManager o los paquetes de instalación sin conexión que figuran en el boletín de Bosch:

.NET y ASP.NET Core: instalar la versión 8.0.33 o 10.0.14 según la rama. En .NET 8, actualizar también la versión x86 si está instalada.

Node.js: instalar el paquete node.js_26.13_x64.zip.

WibuKey: comprobar su presencia en los servidores y puestos de operador mediante el Administrador de dispositivos de Windows. Si la versión es anterior a la 6.72, instalar la 6.72 o posterior. Bosch facilita el paquete Wibukey_6.72.7188.500.zip.

Verificar las versiones, los servicios y las funciones de BIS 360 y retirar los componentes obsoletos. Hasta completar la actualización, segmentar la red, restringir las conexiones desde redes no confiables y limitar el acceso local interactivo a los administradores autorizados.

Cámaras IP IQSIGHT y Bosch:

Descargar el firmware desde el portal de IQSIGHT o desde Remote Portal. Instalar la versión indicada para la plataforma o una posterior compatible:

CPP6, CPP7 y CPP7.3: 7.95.0019.

CPP13: 8.94.0064.

CPP14.1: 9.11.0031.

CPP14.2 y CPP14.3: 9.85.0010 para mantener la rama 9 o 11.03.0124 para la rama 11.

CPP15 y CPP16: 11.03.0124.

Reiniciar la cámara y comprobar la versión en Services > System Overview.

CPP4: no hay actualización disponible. Aislar las cámaras mediante un cortafuegos y permitir únicamente conexiones desde redes o direcciones IP de confianza. Aplicar también estas medidas en los equipos pendientes de actualización y evitar su exposición directa a Internet.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | BOSCH |
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | BOSCH |
| [CVE-2026-84854](https://www.cve.org/CVERecord?id=CVE-2026-84854) | Alta | No | BOSCH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-bosch-3).
