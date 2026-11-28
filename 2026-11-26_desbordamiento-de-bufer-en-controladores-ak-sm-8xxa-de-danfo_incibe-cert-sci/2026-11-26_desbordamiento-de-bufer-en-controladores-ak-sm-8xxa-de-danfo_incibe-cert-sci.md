---
titulo: "Desbordamiento de búfer en controladores AK-SM 8xxA de Danfoss"
slug: "desbordamiento-de-bufer-en-controladores-ak-sm-8xxa-de-danfoss"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-26 00:00:00"
fecha_publicacion_iso: "2026-11-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Configuración Segura", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Remoto", "Sistemas de control industrial", "VPN", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-129713"]
territorio: "Internacional"
identificador: "INCIBE-2026-952"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-controladores-ak-sm-8xxa-de-danfoss"
---


**INCIBE-CERT publicó el 26 de noviembre de 2026 el aviso INCIBE-2026-952 de importancia crítica (5 sobre 5).**

## Recursos afectados

Controladores Danfoss de la serie AK-SM 8xxA con firmware 5.4.0 o anterior.

## Descripción

Carlo Meijer, de Midnight Blue, ha informado sobre 1 vulnerabilidad de severidad crítica en los controladores de refrigeración AK-SM 8xxA de Danfoss. Un atacante remoto sin autenticar podría corromper la memoria del servidor web del controlador y provocar su reinicio, interrumpiendo el acceso a la interfaz de gestión. También se considera posible la ejecución de código con los permisos del servidor web, aunque este efecto no se ha demostrado.

## Solución

Danfoss prevé corregir la vulnerabilidad en la versión 5.5.x. Hasta que esté disponible, recomienda aplicar las siguientes medidas:

Activar el modo estricto (Strict Mode) en todos los controladores afectados.

Retirar la exposición directa a Internet y evitar que los controladores dispongan de direcciones IP públicas.

Permitir el acceso remoto únicamente a través de una VPN segura u otra red protegida.

Configurar contraseñas robustas y únicas para todas las cuentas, incluidas las administrativas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-129713](https://www.cve.org/CVERecord?id=CVE-2026-129713) | Crítica | No | DANFOSS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-bufer-en-controladores-ak-sm-8xxa-de-danfoss).
