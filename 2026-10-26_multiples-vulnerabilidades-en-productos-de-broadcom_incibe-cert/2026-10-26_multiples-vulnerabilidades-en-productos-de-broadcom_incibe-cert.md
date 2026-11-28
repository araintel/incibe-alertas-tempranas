---
titulo: "Múltiples vulnerabilidades en productos de Broadcom"
slug: "multiples-vulnerabilidades-en-productos-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-787"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-787 de importancia crítica (5 sobre 5).**

## Recursos afectados

Security Analytics: 8.2.8, 8.3.1, 8.3.2, 8.4.1.2 y 8.4.1.3.

Symantec Privileged Access Manager (PAM): servidor y dispositivos con PHP vulnerable. El fabricante no publica un intervalo exhaustivo de versiones afectadas.

Los clientes y agentes de PAM, PAM Server Control, A2A, Socket Filter Agents, Windows Proxies y Threat Analytics no están afectados.

## Descripción

Broadcom ha publicado un aviso sobre dos vulnerabilidades críticas de PHP que afectan a Security Analytics y Symantec PAM y podrían permitir ejecutar código de forma remota. Las condiciones de exposición dependen de su integración en cada producto.

La investigación de la división IMS está finalizada. PAM utiliza PHP internamente, pero no expone un servicio web PHP al exterior.

## Solución

Symantec PAM: aplicar 4.2.3.85, 4.2.4.85, 4.3.0.85, 4.3.1.85 o 4.3.2.85, según la versión instalada.

Security Analytics: aplicar el parche previsto para 8.3.2 durante la última semana de octubre cuando esté disponible. Las instalaciones anteriores deberán actualizar primero a 8.3.2. Esa versión sin el parche sigue afectada.

Security Analytics 8.4.1.2 y posteriores: la corrección 8.4.1.4 está prevista para la segunda semana de noviembre.

Broadcom también recomienda actualizar las instalaciones antiguas de OPMS, anteriores a 26.8.x, a 26.8.4 o posterior. ASM Core y las estaciones públicas no están afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | Broadcom |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | Broadcom |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-broadcom).
