---
titulo: "Múltiples vulnerabilidades en IndustrialPI 4 de Pilz"
slug: "multiples-vulnerabilidades-en-industrialpi-4-de-pilz"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-18 00:00:00"
fecha_publicacion_iso: "2026-11-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Apache", "Código arbitrario", "Industria", "PHP", "RCE", "Remoto", "Sistema operativo", "Sistemas de control industrial", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-908"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-industrialpi-4-de-pilz"
---


**INCIBE-CERT publicó el 18 de noviembre de 2026 el aviso INCIBE-2026-908 de importancia crítica (5 sobre 5).**

## Recursos afectados

IndustrialPI 4 con el paquete libapache2-mod-php8.2 en una versión anterior a 8.2.35-1 y alguna de las siguientes imágenes de IndustrialPI OS:

10.06.2025

23.06.2025

25.12.2025

15.06.2026

## Descripción

Pilz, en coordinación con CERT@VDE, ha publicado 2 vulnerabilidades, 1 de severidad crítica y 1 alta, en el intérprete PHP que utiliza la interfaz web de IndustrialPI 4. Un atacante remoto sin autenticar podría ejecutar código en el equipo con los permisos del servicio web.

## Solución

Actualizar el paquete libapache2-mod-php8.2 a la versión 8.2.35-1 o posterior en cada IndustrialPI 4 afectado. Después de la actualización, comprobar la versión instalada del paquete. La versión de la imagen del sistema operativo, por sí sola, no permite verificar que se haya aplicado la corrección.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | PILZ |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | PILZ |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-industrialpi-4-de-pilz).
