---
titulo: "Desbordamiento de memoria en productos de Citrix"
slug: "desbordamiento-de-memoria-en-productos-de-citrix"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-06 00:00:00"
fecha_publicacion_iso: "2026-10-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Vulnerabilidad"]
cve: ["CVE-2026-88779"]
territorio: "Internacional"
identificador: "INCIBE-2026-699"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-memoria-en-productos-de-citrix"
---


**INCIBE-CERT publicó el 6 de octubre de 2026 el aviso INCIBE-2026-699 de importancia alta (4 sobre 5).**

## Recursos afectados

NetScaler ADC y NetScaler Gateway 14.1, versiones anteriores a 14.1-73.41;

NetScaler ADC y NetScaler Gateway 13.1, versiones anteriores a 13.1-64.28;

NetScaler ADC 14.1-FIPS, versiones anteriores a 14.1-73.41 FIPS;

NetScaler ADC 13.1-FIPS y 13.1-NDcPP, versiones anteriores a 13.1-37.282.

También están afectados los despliegues híbridos de Secure Private Access que utilicen instancias de NetScaler vulnerables.

La vulnerabilidad solamente puede explotarse cuando NetScaler ADC o NetScaler Gateway están configurados como proveedor de servicios SAML —SAML SP— o proveedor de identidad SAML —SAML IdP—.

## Descripción

Bishop Fox y watchTowr han informado sobre una vulnerabilidad de severidad alta que, en caso de ser explotada, podría provocar un desbordamiento de memoria y causar una denegación de servicio (DoS).

## Solución

Actualizar los productos afectados a las siguientes versiones o posteriores:

NetScaler ADC y NetScaler Gateway 14.1: 14.1-73.41;

NetScaler ADC y NetScaler Gateway 13.1: 13.1-64.28;

NetScaler ADC 14.1-FIPS: 14.1-73.41 FIPS;

NetScaler ADC 13.1-FIPS y 13.1-NDcPP: 13.1-37.282.

Los servicios en la nube administrados por Citrix ya han sido actualizados y no requieren ninguna actuación por parte de sus clientes.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-88779](https://www.cve.org/CVERecord?id=CVE-2026-88779) | Alta | No | CITRIX |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/desbordamiento-de-memoria-en-productos-de-citrix).
