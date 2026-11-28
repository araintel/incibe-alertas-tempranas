---
titulo: "Múltiples vulnerabilidades en productos de Moxa"
slug: "multiples-vulnerabilidades-en-productos-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-02-06 00:00:00"
fecha_publicacion_iso: "2026-02-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-0714", "CVE-2026-0715"]
territorio: "Internacional"
identificador: ""
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-moxa-2"
---


**INCIBE-CERT publicó el 6 de febrero de 2026 este aviso de importancia alta (4 sobre 5).**

## Recursos afectados

Productos de la serie UC, OS image (MIL v3.4.1):UC-1200A Series, v1.4 y anteriores;

UC-2200A Series, v1.4 y anteriores;

UC-3400A Series, v1.2 y anteriores;

UC-4400A Series, v1.3 y anteriores;

UC-8200 Series, v1.5 y anteriores;

Productos de la serie V, OS image (MIL3):V1200 Series, v1.2.0 y anteriores;

Productos de la serie V2406C Series, OS image (MIL2):V2406C WL Models, v1.2 y anteriores.

## Descripción

Cyloq ha descubierto 2 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir realizar denegaciones de servicio temporales y el descifrado offline de contenidos eMMC.

## Solución

Para los productos de las Series UC y V hay un parche que resuelve la vulnerabilidad [CVE-2026-0714](https://www.cve.org/CVERecord?id=CVE-2026-0714) que es conveniente descargar con el siguiente comando según el producto (sin las comillas):

UC-1200A Series: '$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-am64x=5.10.234-cip57-rt25-moxa9-1+deb11u2'

UC-2200A Series: '$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-am64x=5.10.234-cip57-rt25-moxa9-1+deb11u2'

UC-3400A Series: '$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-am62x=5.10.234-cip57-rt25-moxa9-1+deb11u2'

UC-4400A Series: '$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-imx8mp=5.10.234-cip57-rt25-moxa9-1+deb11u2'

UC-8200 Series: '$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-imx7d=5.10.234-cip57-rt25-moxa9-1+deb11u2'

V1200 Series:'$ sudo apt update && sudo apt install linux-image-5.10.0-cip-rt-moxa-imx8mp=5.10.234-cip57-rt25-moxa9-1+deb11u2'

Una vez descargado el parche, habría que reiniciar el sistema y asegurarse de que el producto está actualizado a la última versión con los siguientes comandos, sin las comillas:

'$ sudo reboot'

'$ dpkg-query -W linux-image-5.10.0-cip-rt-moxa*'

Para el producto de la serie V2406C y en todos los casos para la otra vulnerabilidad, no existe un parche que solucione el problema, pero se recomienda realizar las siguientes acciones de mitigación:

Para los usuarios de las Series UC y V, se recomienda cambiar la contraseña por defecto del gestor de arranque. Puede encontrar más información de cómo hacerlo en el manual de "Moxa Industrial Linux 3.x (Debian 11) Arm-based Computers Manual (with Security Hardening Guide)" versión 3.1 o posterior, página 123.

Para los modelos V2406C WL, ejecute el dispositivo en un entorno con control de acceso físico.

En cualquier caso, se recomienda tener las redes, los dispositivos físicos y sus acceso físicos debidamente securizados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-0714](https://www.cve.org/CVERecord?id=CVE-2026-0714) | alta | no | Moxa |
| [CVE-2026-0715](https://www.cve.org/CVERecord?id=CVE-2026-0715) | alta | no | Moxa |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-moxa-2).
