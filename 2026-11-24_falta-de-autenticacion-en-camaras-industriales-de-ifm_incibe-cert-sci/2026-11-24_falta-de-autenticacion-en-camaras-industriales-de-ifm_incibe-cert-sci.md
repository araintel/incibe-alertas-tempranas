---
titulo: "Falta de autenticación en cámaras industriales de ifm"
slug: "falta-de-autenticacion-en-camaras-industriales-de-ifm"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-24 00:00:00"
fecha_publicacion_iso: "2026-11-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Comunicaciones y redes", "Configuración Segura", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Dispositivo", "Industria", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-121613"]
territorio: "Internacional"
identificador: "INCIBE-2026-940"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/falta-de-autenticacion-en-camaras-industriales-de-ifm"
---


**INCIBE-CERT publicó el 24 de noviembre de 2026 el aviso INCIBE-2026-940 de importancia crítica (5 sobre 5).**

## Recursos afectados

O3D300, O3D302, O3D310, O3D312, O3D314 y O3D354: firmware 1.71.10735 y 1.90.119.

O3D301, O3D303, O3D305, O3D311, O3D353 y O3D355: firmware 1.71.10735 y 1.90.107.

O3D304: firmware 1.90.119.

O3D361: firmware 1.20.6381.

O3DP01, O3DP03, O3DP21 y O3DP23: firmware 2.10.16.

O3X120 y O3X130: firmware 2.0.10412.

## Descripción

Chris Steeves en coodinación con CERT@VDE ha publicado sobre 1 vulnerabilidad de severidad crítica en 20 modelos de cámaras industriales de ifm. Un atacante remoto con acceso a la interfaz afectada podría reiniciar la cámara, alterar su funcionamiento o instalar firmware malicioso y tomar el control del dispositivo.

## Solución

ifm indica que actualmente no hay una corrección disponible. Aislar las cámaras afectadas en un segmento de red dedicado, restringir el acceso a los sistemas y usuarios autorizados y permitir únicamente los protocolos, puertos y servicios necesarios para la operación. Evitar la exposición directa a Internet y a otras redes no fiables.

Las medidas del fabricante están recogidas en el documento CSAF de ifm.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-121613](https://www.cve.org/CVERecord?id=CVE-2026-121613) | Crítica | No | IFM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/falta-de-autenticacion-en-camaras-industriales-de-ifm).
