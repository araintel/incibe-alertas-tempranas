---
titulo: "Múltiples vulnerabilidades en productos de Citrix"
slug: "multiples-vulnerabilidades-en-productos-de-citrix"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-13 00:00:00"
fecha_publicacion_iso: "2026-11-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Vulnerabilidad"]
cve: ["CVE-2026-107407", "CVE-2026-107408", "CVE-2026-107409", "CVE-2026-107410", "CVE-2026-107412", "CVE-2026-107415", "CVE-2026-111334", "CVE-2026-120864", "CVE-2026-120868", "CVE-2026-120869"]
territorio: "Internacional"
identificador: "INCIBE-2026-863"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-3"
---


**INCIBE-CERT publicó el 13 de noviembre de 2026 el aviso INCIBE-2026-863 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones con soporte de los productos gestionados por el cliente:

Citrix NetScaler ADC y Citrix NetScaler Gateway 14.1, anteriores a 14.1-73.57.

Citrix NetScaler ADC y Citrix NetScaler Gateway 13.1, anteriores a 13.1-64.39.

Citrix NetScaler ADC 14.1-FIPS, anteriores a 14.1-73.58 FIPS.

Citrix NetScaler ADC 13.1-FIPS y 13.1-NDcPP, anteriores a 13.1-37.293.

Citrix NetScaler Console 14.1, anteriores a 14.1-74.34.

También están afectadas las instancias vulnerables de NetScaler utilizadas en despliegues de Secure Private Access Hybrid.

## Descripción

Citrix ha publicado 29 vulnerabilidades, de las cuales 10 son críticas. En caso de ser explotadas podrían permitir a un atacante omitir los controles de autenticación o provocar una denegación de servicio

## Solución

Actualizar cuanto antes a las siguientes versiones o a una posterior de la rama correspondiente:

Citrix NetScaler ADC y Citrix NetScaler Gateway 14.1 a 14.1-73.57.

Citrix NetScaler ADC y Citrix NetScaler Gateway 13.1 a 13.1-64.39.

Citrix NetScaler ADC 14.1-FIPS a 14.1-73.58 FIPS.

Citrix NetScaler ADC 13.1-FIPS y 13.1-NDcPP a 13.1-37.293.

Citrix NetScaler Console 14.1 a 14.1-74.34.

Citrix indica actualizar primero las instancias de NetScaler ADC y NetScaler Gateway y después NetScaler Console. Los boletines CTX697305 y CTX697320 recogen las correcciones. La guía de actualización de Citrix detalla el orden y el procedimiento aplicable a las instalaciones de NetScaler Console con licencias heredadas basadas en archivo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-120868](https://www.cve.org/CVERecord?id=CVE-2026-120868) | Crítica | No | CITRIX |
| [CVE-2026-107407](https://www.cve.org/CVERecord?id=CVE-2026-107407) | Crítica | No | CITRIX |
| [CVE-2026-107408](https://www.cve.org/CVERecord?id=CVE-2026-107408) | Crítica | No | CITRIX |
| [CVE-2026-107409](https://www.cve.org/CVERecord?id=CVE-2026-107409) | Crítica | No | CITRIX |
| [CVE-2026-107410](https://www.cve.org/CVERecord?id=CVE-2026-107410) | Crítica | No | CITRIX |
| [CVE-2026-107412](https://www.cve.org/CVERecord?id=CVE-2026-107412) | Crítica | No | CITRIX |
| [CVE-2026-107415](https://www.cve.org/CVERecord?id=CVE-2026-107415) | Crítica | No | CITRIX |
| [CVE-2026-111334](https://www.cve.org/CVERecord?id=CVE-2026-111334) | Crítica | No | CITRIX |
| [CVE-2026-120864](https://www.cve.org/CVERecord?id=CVE-2026-120864) | Crítica | No | CITRIX |
| [CVE-2026-120869](https://www.cve.org/CVERecord?id=CVE-2026-120869) | Crítica | No | CITRIX |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-3).
