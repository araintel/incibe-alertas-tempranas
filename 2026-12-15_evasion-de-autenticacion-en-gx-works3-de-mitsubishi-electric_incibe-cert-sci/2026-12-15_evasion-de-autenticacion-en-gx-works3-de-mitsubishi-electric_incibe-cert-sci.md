---
titulo: "Omisión de autenticación en GX Works3 de Mitsubishi Electric"
slug: "omision-de-autenticacion-en-gx-works3-de-mitsubishi-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-15 00:00:00"
fecha_publicacion_iso: "2026-12-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Configuración Segura", "Contraseña", "Integridad", "PLC", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-128787"]
territorio: "Internacional"
identificador: "INCIBE-2026-1025"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/evasion-de-autenticacion-en-gx-works3-de-mitsubishi-electric"
---


**INCIBE-CERT publicó el 15 de diciembre de 2026 el aviso INCIBE-2026-1025 de importancia crítica (5 sobre 5).**

## Recursos afectados

GX Works3, todas las versiones.

## Descripción

Arnav Gavli ha informado sobre 1 vulnerabilidad de severidad crítica en la función Block Password de GX Works3. Un atacante local con acceso a los archivos del proyecto podría eludir la protección por contraseña y consultar, modificar, dañar o eliminar la información protegida de los programas de control.

## Solución

Mitsubishi Electric recomienda combinar las dos medidas siguientes para proteger los proyectos:

Comprobar la versión de GX Works3 en el equipo de ingeniería. Si es anterior a la 1.096A, descargar GX Works3 en su versión 1.096A o posterior, descomprimir el archivo ZIP y ejecutar el instalador.

Establecer la versión de seguridad de cada proyecto en «2». Para ello, consultar el apartado 15.9 del manual GX Works3 Operating Manual, disponible en e-Manual Viewer. El apartado 1.9 explica cómo consultar la versión instalada.

La instalación de la versión 1.096A o posterior debe acompañarse del cambio de configuración del proyecto. El boletín de Mitsubishi Electric recomienda además las siguientes medidas:

Mantener el equipo en la red local y bloquear el acceso remoto desde equipos, usuarios o redes que no sean de confianza. Utilizar cortafuegos y una VPN para las conexiones remotas autorizadas.

Limitar el acceso físico al equipo de ingeniería y a los equipos y dispositivos de red que se comunican con él.

Instalar un antivirus y evitar abrir enlaces o archivos adjuntos de procedencia desconocida.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-128787](https://www.cve.org/CVERecord?id=CVE-2026-128787) | Crítica | No | MITSUBISHI ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/evasion-de-autenticacion-en-gx-works3-de-mitsubishi-electric).
