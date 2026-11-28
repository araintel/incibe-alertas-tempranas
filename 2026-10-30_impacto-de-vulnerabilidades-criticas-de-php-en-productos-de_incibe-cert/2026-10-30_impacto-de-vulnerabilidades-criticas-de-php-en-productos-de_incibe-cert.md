---
titulo: "[Actualización 30/10/2026] Impacto de vulnerabilidades críticas de PHP en productos de Palo Alto Networks"
slug: "actualizacion-30-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-30 00:00:00"
fecha_publicacion_iso: "2026-10-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-775"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks"
---


**INCIBE-CERT publicó el 30 de octubre de 2026 el aviso INCIBE-2026-775 de importancia crítica (5 sobre 5).**

## Recursos afectados

PAN-OS, ramas 12.2, 12.1, 11.2, 11.1 y 10.2, en versiones anteriores a las correcciones previstas por el fabricante.

Panorama, todas las versiones.

WildFire Appliance WF-500 y WF-500-B, todas las versiones.

En PAN-OS, la afectación se limita a la interfaz web de administración, incluidos HTTPS y XML API. Las interfaces del plano de datos están afectadas si tienen asociado un perfil de administración.

## Descripción

[AVISO PRELIMINAR] Palo Alto Networks ha publicado un aviso sobre el impacto de dos vulnerabilidades...

## Solución

El fabricante prevé publicar las correcciones de PAN-OS entre el 26 y el 30 de octubre de 2026, según la rama. Las fechas son estimadas y pueden cambiar. Las correcciones de Panorama y WildFire Appliance no tienen fecha anunciada.

Consultar la matriz de versiones del boletín del fabricante y aplicar las actualizaciones cuando estén disponibles.

Mientras tanto, restringir la administración de PAN-OS y Panorama a direcciones IP internas de confianza. La protección mediante Threat Prevention requiere configurar la inspección del tráfico de administración conforme a las instrucciones del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No definido | PALO ALTO NETWORKS |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No definido | PALO ALTO NETWORKS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-palo-alto-networks).
