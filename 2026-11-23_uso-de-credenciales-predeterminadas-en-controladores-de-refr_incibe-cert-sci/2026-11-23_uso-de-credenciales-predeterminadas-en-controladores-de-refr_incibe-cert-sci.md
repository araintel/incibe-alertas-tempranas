---
titulo: "Uso de credenciales predeterminadas en controladores de refrigeración de Danfoss"
slug: "uso-de-credenciales-predeterminadas-en-controladores-de-refrigeracion-de-danfoss"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-23 00:00:00"
fecha_publicacion_iso: "2026-11-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Configuración Segura", "Contraseña", "Control de acceso", "Industria", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-127057"]
territorio: "Internacional"
identificador: "INCIBE-2026-932"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-predeterminadas-en-controladores-de-refrigeracion-de-danfoss"
---


**INCIBE-CERT publicó el 23 de noviembre de 2026 el aviso INCIBE-2026-932 de importancia crítica (5 sobre 5).**

## Recursos afectados

Danfoss AK-SC 355, todas las versiones.

Danfoss AK-SM 800 Series de la generación anterior, todas las versiones.

## Descripción

Danfoss ha publicado 1 vulnerabilidad de severidad crítica en sus controladores de refrigeración. Un atacante con acceso a la interfaz de gestión podría utilizar una contraseña predeterminada, débil o conocida para acceder sin autorización y modificar parámetros como la temperatura o los umbrales de alarma. Estos cambios podrían comprometer la conservación de los productos refrigerados.

## Solución

Retirar de Internet las interfaces de gestión expuestas mediante direcciones IP públicas. Si la instalación requiere mantenimiento remoto, permitirlo únicamente a través de una VPN segura o de una red protegida.

Sustituir las contraseñas predeterminadas o compartidas por contraseñas robustas y distintas para cada controlador.

Planificar la sustitución de los AK-SC 355 y AK-SM 800 por equipos de la serie AK-SM 800A para seguir recibiendo actualizaciones de seguridad. Danfoss no ofrece una versión corregida para los dos modelos antiguos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127057](https://www.cve.org/CVERecord?id=CVE-2026-127057) | Crítica | No | Danfoos |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-credenciales-predeterminadas-en-controladores-de-refrigeracion-de-danfoss).
