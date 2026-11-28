---
titulo: "Múltiples vulnerabilidades en productos de Citrix"
slug: "multiples-vulnerabilidades-en-productos-de-citrix"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-28 00:00:00"
fecha_publicacion_iso: "2026-09-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Explotación", "RCE", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-88771", "CVE-2026-88772", "CVE-2026-88773", "CVE-2026-88774", "CVE-2026-88775", "CVE-2026-88776", "CVE-2026-88777", "CVE-2026-88778"]
territorio: "Internacional"
identificador: "INCIBE-2026-667"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-1"
---


**INCIBE-CERT publicó el 28 de septiembre de 2026 el aviso INCIBE-2026-667 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones compatibles de NetScaler ADC y NetScaler Gateway:

NetScaler ADC y NetScaler Gateway 14.1, anteriores a 14.1-73.37;

NetScaler ADC y NetScaler Gateway 13.1, anteriores a 13.1-64.23;

NetScaler ADC 14.1-FIPS, anteriores a 14.1-73.37 FIPS;

NetScaler ADC 13.1-FIPS y 13.1-NDcPP, anteriores a 13.1-37.279.

También están afectados los despliegues híbridos de Secure Private Access que utilicen instancias de NetScaler.

El aviso no afecta a los servicios en la nube administrados directamente por Citrix, ya que el fabricante se encarga de actualizarlos.

## Descripción

Michael Tucker, Chew Keong Tan, Alex Bernier y Maxim Suhanov han informado sobre 8 vulnerabilidades: 3 de severidad crítica y 5 de severidad alta que, en caso de ser explotadas, podrían permitir la ejecución remota de código, la denegación de servicio (DoS), el contrabando de peticiones HTTP, la evasión de políticas de seguridad o la predicción de números de secuencia TCP.

Citrix ha confirmado la explotación activa de [CVE-2026-88771](https://www.cve.org/CVERecord?id=CVE-2026-88771) y [CVE-2026-88772](https://www.cve.org/CVERecord?id=CVE-2026-88772) en instalaciones de NetScaler que no habían sido actualizadas.

## Solución

Actualizar los productos afectados a las siguientes versiones:

NetScaler ADC y NetScaler Gateway 14.1: versión 14.1-73.37 o posterior;

NetScaler ADC y NetScaler Gateway 13.1: versión 13.1-64.23 o posterior;

NetScaler ADC 14.1-FIPS: versión 14.1-73.37 FIPS o posterior;

NetScaler ADC 13.1-FIPS y 13.1-NDcPP: versión 13.1-37.279 o posterior.

Para corregir [CVE-2026-88778](https://www.cve.org/CVERecord?id=CVE-2026-88778) también se debe habilitar la función Enhanced ISN Generation, siguiendo las instrucciones facilitadas por Citrix.

Debido a la explotación activa de dos de las vulnerabilidades, antes de actualizar se recomienda conservar las evidencias disponibles y comprobar si existen indicios de compromiso. Esto incluye recopilar los registros, generar una instantánea de las instancias virtuales y obtener un paquete de soporte técnico.

Si se detectan indicios de compromiso, se recomienda aislar el dispositivo, revocar las credenciales y los certificados almacenados, investigar los sistemas conectados y reconstruir la instancia a partir de una copia de seguridad conocida y anterior al incidente.

Las interfaces de administración de NetScaler no deben estar expuestas directamente a Internet.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-88771](https://www.cve.org/CVERecord?id=CVE-2026-88771) | Crítica | Si | Citrix |
| [CVE-2026-88772](https://www.cve.org/CVERecord?id=CVE-2026-88772) | Crítica | Si | Citrix |
| [CVE-2026-88773](https://www.cve.org/CVERecord?id=CVE-2026-88773) | Crítica | No | Citrix |
| [CVE-2026-88774](https://www.cve.org/CVERecord?id=CVE-2026-88774) | Alta | No | Citrix |
| [CVE-2026-88775](https://www.cve.org/CVERecord?id=CVE-2026-88775) | Alta | No | Citrix |
| [CVE-2026-88776](https://www.cve.org/CVERecord?id=CVE-2026-88776) | Alta | No | Citrix |
| [CVE-2026-88777](https://www.cve.org/CVERecord?id=CVE-2026-88777) | Alta | No | Citrix |
| [CVE-2026-88778](https://www.cve.org/CVERecord?id=CVE-2026-88778) | Alta | No | Citrix |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-citrix-1).
