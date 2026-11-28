---
titulo: "Múltiples vulnerabilidades en Universal Gateways de MBS"
slug: "multiples-vulnerabilidades-en-universal-gateways-de-mbs"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-10 00:00:00"
fecha_publicacion_iso: "2026-06-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Código arbitrario", "Control de acceso", "Divulgación de información", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-35075", "CVE-2026-35076", "CVE-2026-35077", "CVE-2026-35078", "CVE-2026-35079", "CVE-2026-35080", "CVE-2026-35081", "CVE-2026-35082", "CVE-2026-35083", "CVE-2026-35084", "CVE-2026-35085"]
territorio: "Internacional"
identificador: "INCIBE-2026-409"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-universal-gateways-de-mbs"
---


**INCIBE-CERT publicó el 10 de junio de 2026 el aviso INCIBE-2026-409 de importancia crítica (5 sobre 5).**

## Recursos afectados

Todas las pasarelas Universal Gateway (UGW) de MBS con firmware anterior a V6_0_0_7, incluyendo:

Double-A Profibus

Double-A x-link

Double-X CAN

Double-X DALI

Double-X KNX

Double-X LON

Double-X M-Bus

Double-X PROFINET

Double-X x-link

Single-A

Single-X

Triple-X KNX+DALI

Triple-X KNX+LON

Triple-X KNX+M-Bus

Triple-X PROFINET+DALI

Triple-X PROFINET+KNX

Triple-X PROFINET+LON

Triple-X PROFINET+M-Bus

## Descripción

Daniel Hulliger, Damian Pfammatter y Adrien Rey en coordinación con el CERT@VDE y MBS han publicado 11 vulnerabilidades: 1 de severidad crítica y 10 altas que, en caso de ser explotadas, podrían permitir a un atacante acceder a información confidencial, eliminar archivos arbitrarios, finalizar procesos del sistema, obtener acceso no autorizado mediante credenciales embebidas o ejecutar código arbitrario con grandes privilegios, comprometiendo directamente el dispositivo afectado.

## Solución

MBS recomienda actualizar los dispositivos afectados a la versión de firmware V6_0_0_7 o posterior.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-35075](https://www.cve.org/CVERecord?id=CVE-2026-35075) | Crítica | No | MBS |
| [CVE-2026-35076](https://www.cve.org/CVERecord?id=CVE-2026-35076) | Alta | No | MBS |
| [CVE-2026-35077](https://www.cve.org/CVERecord?id=CVE-2026-35077) | Alta | No | MBS |
| [CVE-2026-35078](https://www.cve.org/CVERecord?id=CVE-2026-35078) | Alta | No | MBS |
| [CVE-2026-35079](https://www.cve.org/CVERecord?id=CVE-2026-35079) | Alta | No | MBS |
| [CVE-2026-35080](https://www.cve.org/CVERecord?id=CVE-2026-35080) | Alta | No | MBS |
| [CVE-2026-35081](https://www.cve.org/CVERecord?id=CVE-2026-35081) | Alta | No | MBS |
| [CVE-2026-35082](https://www.cve.org/CVERecord?id=CVE-2026-35082) | Alta | No | MBS |
| [CVE-2026-35083](https://www.cve.org/CVERecord?id=CVE-2026-35083) | Alta | No | MBS |
| [CVE-2026-35084](https://www.cve.org/CVERecord?id=CVE-2026-35084) | Alta | No | MBS |
| [CVE-2026-35085](https://www.cve.org/CVERecord?id=CVE-2026-35085) | Alta | No | MBS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-universal-gateways-de-mbs).
