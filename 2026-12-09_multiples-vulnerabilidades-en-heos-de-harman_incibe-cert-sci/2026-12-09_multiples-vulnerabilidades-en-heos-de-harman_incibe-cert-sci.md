---
titulo: "Múltiples vulnerabilidades en HEOS de Harman"
slug: "multiples-vulnerabilidades-en-heos-de-harman"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Dispositivo", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-137830", "CVE-2026-143944"]
territorio: "Internacional"
identificador: "INCIBE-2026-986"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-heos-de-harman"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-986 de importancia crítica (5 sobre 5).**

## Recursos afectados

Dispositivos HEOS basados en la plataforma AIOS-6 con firmware anterior a 3.139.175.

## Descripción

Harman, en coordinación con CERT@VDE, ha publicado 2 vulnerabilidades de severidad crítica en el proceso de actualización de HEOS. Un atacante sin autenticar con acceso de red al equipo podría instalar una versión manipulada del sistema, ejecutar código con privilegios de root y mantener el control del dispositivo tras un reinicio.

## Solución

Instalar la versión 3.139.175 o posterior a través del servicio de actualización de HEOS. Esta medida de contención deshabilita la actualización local y solo admite la distribución desde la nube de HEOS. La comprobación de la firma criptográfica de todo el paquete, incluido el sistema de archivos raíz, está pendiente de una actualización posterior. Consultar el documento CSAF de VDE-2026-194.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-143944](https://www.cve.org/CVERecord?id=CVE-2026-143944) | Crítica | No | HARMAN |
| [CVE-2026-137830](https://www.cve.org/CVERecord?id=CVE-2026-137830) | Crítica | No | HARMAN |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-heos-de-harman).
