---
titulo: "Múltiples vulnerabilidades en productos de Citrix"
slug: "multiples-vulnerabilidades-en-productos-de-citrix"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-799"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-2"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-799 de importancia crítica (5 sobre 5).**

## Recursos afectados

NetScaler ADC y NetScaler Gateway 14.1, anteriores a 14.1-73.49.

NetScaler ADC y NetScaler Gateway 13.1, anteriores a 13.1-64.32.

NetScaler ADC 14.1-FIPS, anteriores a 14.1-73.49 FIPS.

NetScaler ADC 13.1-FIPS y 13.1-NDcPP, anteriores a 13.1.37.286.

La afectación corresponde a las interfaces de administración que utilizan PHP: NSIP, SNIP con administración habilitada y Cluster IP.

## Descripción

Los investigadores lcfr-hax, sagitzadik-wiz, tomash-areion y amyb-oai han informado sobre 2 vulnerabilidades de severidad crítica de PHP que afectan a NetScaler ADC y NetScaler Gateway. Su explotación podría permitir a un atacante sin autenticación ejecutar código en el contexto del proceso PHP afectado.

## Solución

Actualizar a las siguientes versiones o posteriores de la misma rama:

NetScaler ADC y NetScaler Gateway: 14.1-73.49 o 13.1-64.32.

NetScaler ADC 14.1-FIPS: 14.1-73.49 FIPS.

NetScaler ADC 13.1-FIPS y 13.1-NDcPP: 13.1.37.286.

Consultar el boletín CTX697263.

Restringir el acceso GUI y API de todas las direcciones de administración a redes administrativas de confianza y bloquear su acceso desde Internet, siguiendo la guía de Citrix.

Los servicios en la nube gestionados por Citrix ya están corregidos y no requieren actuaciones de sus clientes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No | CITRIX |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No | CITRIX |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-2).
