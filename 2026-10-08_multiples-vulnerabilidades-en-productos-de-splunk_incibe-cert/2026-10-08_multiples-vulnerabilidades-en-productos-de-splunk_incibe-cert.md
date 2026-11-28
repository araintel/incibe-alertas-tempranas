---
titulo: "Múltiples vulnerabilidades en productos de Splunk"
slug: "multiples-vulnerabilidades-en-productos-de-splunk"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-08 00:00:00"
fecha_publicacion_iso: "2026-10-08T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Código arbitrario", "Escalada de privilegios", "Inyección", "RCE", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-76264", "CVE-2026-76265", "CVE-2026-76268", "CVE-2026-76272", "CVE-2026-76280", "CVE-2026-76281", "CVE-2026-76284"]
territorio: "Internacional"
identificador: "INCIBE-2026-716"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-splunk"
---


**INCIBE-CERT publicó el 8 de octubre de 2026 el aviso INCIBE-2026-716 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones de Splunk Enterprise:

10.4.0 a 10.4.2;

10.2.0 a 10.2.6;

10.0.0 a 10.0.9;

9.4.0 a 9.4.14.

También están afectadas las versiones de Splunk Secure Gateway anteriores a 3.10.11, 3.9.25 y 3.8.72 por determinadas vulnerabilidades.

## Descripción

Splunk ha publicado 22 vulnerabilidades: 3 de severidad crítica, 3 de severidad alta y 16 de severidad media que, en caso de ser explotadas, podrían permitir la ejecución remota de código, la escalada de privilegios, el acceso no autorizado a información, la inyección SQL, Server-Side Request Forgery (SSRF) o provocar una denegación de servicio (DoS).

## Solución

Actualizar Splunk Enterprise a una de las siguientes versiones, según la rama utilizada:

10.4.3 o posterior;

10.2.7 o posterior;

10.0.10 o posterior;

9.4.15 o posterior.

Actualizar Splunk Secure Gateway a las versiones 3.10.11, 3.9.25 o 3.8.72, según corresponda.

Splunk indica que las vulnerabilidades [CVE-2026-76264](https://www.cve.org/CVERecord?id=CVE-2026-76264), [CVE-2026-76265](https://www.cve.org/CVERecord?id=CVE-2026-76265), [CVE-2026-76272](https://www.cve.org/CVERecord?id=CVE-2026-76272) y [CVE-2026-76280](https://www.cve.org/CVERecord?id=CVE-2026-76280) requieren medidas adicionales, descritas en el boletín del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76268](https://www.cve.org/CVERecord?id=CVE-2026-76268) | Crítica | No | SPLUNK |
| [CVE-2026-76281](https://www.cve.org/CVERecord?id=CVE-2026-76281) | Crítica | No | SPLUNK |
| [CVE-2026-76284](https://www.cve.org/CVERecord?id=CVE-2026-76284) | Crítica | No | SPLUNK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-splunk).
