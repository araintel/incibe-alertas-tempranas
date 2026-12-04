---
titulo: "Múltiples vulnerabilidades en productos de ABB"
slug: "multiples-vulnerabilidades-en-productos-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-03 00:00:00"
fecha_publicacion_iso: "2026-12-03T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Escalada de privilegios", "PHP", "Sistemas de control industrial", "Suplantación", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-111497", "CVE-2026-123007", "CVE-2026-123633", "CVE-2026-16010", "CVE-2026-18377", "CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-976"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-abb-10"
---


**INCIBE-CERT publicó el 3 de diciembre de 2026 el aviso INCIBE-2026-976 de importancia crítica (5 sobre 5).**

## Recursos afectados

MNS Digital Gateway/MLink HW2/3, versión 1TGE131172R0010 y anteriores.

ABB Ability Edgenius Gateway y Edgenius Server, versión 3.2.4.1 y anteriores, cuando utilicen Dashboard, Streaming Calculation Engine, Structuring Tool o Principal Manager.

ABB Ability APM Predict, versión 25.2.1 y anteriores.

ABB Ability AssetInsight 2.0 y 2.1 sobre OPTIMAX 6.3, y AssetInsight 2.2 sobre OPTIMAX 6.4.1.

## Descripción

ABB ha publicado 3 boletines sobre 18 vulnerabilidades en sus productos industriales, 8 de severidad crítica y 10 altas. Según el producto y el fallo explotado, un atacante podría ejecutar código de forma remota, interrumpir el servicio, suplantar a otros usuarios o modificar y eliminar activos del modelo de información industrial.

## Solución

MNS Digital Gateway/MLink HW2/3. ABB continúa preparando una corrección. Mientras tanto, recomienda limitar el acceso HTTP y HTTPS a redes de confianza y personal autorizado mediante segmentación y reglas de cortafuegos, y evitar el uso de dispositivos extraíbles NTFS de procedencia desconocida. Como alternativa para los fallos de PHP, la imagen de aplicación más reciente de MNS Digital Gateway HW4 incorpora las correcciones.

Edgenius Gateway y Edgenius Server. Actualizar a la versión 3.2.5.0, que incluye las correcciones de los cuatro componentes afectados.

APM Predict. Actualizar a la versión 26.1.

AssetInsight 2.0 y 2.1 sobre OPTIMAX 6.3. Instalar el parche don_osupdate_v6.3.1-261103 siguiendo las instrucciones de ABB del documento 4JDE001835. El fabricante recomienda además migrar a la versión más reciente de AssetInsight por la proximidad del fin de soporte de ambas ramas.

AssetInsight 2.2 sobre OPTIMAX 6.4.1. Instalar el parche don_osupdate_v6.4.1-261123 siguiendo el documento 4JDE001835.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | ABB |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | ABB |
| [CVE-2026-16010](https://www.cve.org/CVERecord?id=CVE-2026-16010) | Crítica | No | ABB |
| [CVE-2026-18377](https://www.cve.org/CVERecord?id=CVE-2026-18377) | Crítica | No | ABB |
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | ABB |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | ABB |
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | ABB |
| [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) | Crítica | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-abb-10).
