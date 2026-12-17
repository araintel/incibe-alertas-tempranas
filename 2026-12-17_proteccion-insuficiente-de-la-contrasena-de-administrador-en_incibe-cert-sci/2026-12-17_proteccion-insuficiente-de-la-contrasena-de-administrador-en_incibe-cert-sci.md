---
titulo: "Protección insuficiente de la contraseña de administrador en productos de Econolite"
slug: "proteccion-insuficiente-de-la-contrasena-de-administrador-en-productos-de-econolite"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Contraseña", "Control de acceso", "Dispositivo", "Linux", "Sector transporte", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-28706"]
territorio: "Internacional"
identificador: "INCIBE-2026-1037"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/proteccion-insuficiente-de-la-contrasena-de-administrador-en-productos-de"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1037 de importancia crítica (5 sobre 5).**

## Recursos afectados

Controladores de tráfico Econolite Cobalt, 2070-LX y 2070-LX+ con versiones de EBOS anteriores a 06.19.00.

## Descripción

Matt Wiseman, de Cisco Talos, ha informado sobre 1 vulnerabilidad de severidad crítica en los controladores de tráfico de Econolite. Un atacante que ya dispusiera de privilegios elevados en un equipo podría recuperar la contraseña predeterminada de la cuenta root. Si otros controladores conservaran esa misma contraseña y admitieran el acceso con ella, el atacante podría administrarlos sin autorización.

## Solución

Econolite recomienda instalar una de estas combinaciones, según la rama de EOS utilizada.

EOS 3.2.91 con EBOS 06.19.00.

EOS 4.1.0 o posterior con EBOS 06.20.00 o posterior. El fabricante ha publicado EOS 4.1.1.

La actualización elimina las credenciales predeterminadas, refuerza el almacenamiento de las contraseñas y deshabilita por defecto el acceso con contraseña a la cuenta root. Si se necesita una contraseña para utilizar Remote Installer, configurar una robusta y distinta en cada controlador, de acuerdo con el boletín técnico TB2141.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-28706](https://www.cve.org/CVERecord?id=CVE-2026-28706) | Crítica | No | ECONOLITE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/proteccion-insuficiente-de-la-contrasena-de-administrador-en-productos-de).
