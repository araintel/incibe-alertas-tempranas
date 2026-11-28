---
titulo: "Múltiples vulnerabilidades en monta.app de Monta"
slug: "multiples-vulnerabilidades-en-monta-app-de-monta"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-02 00:00:00"
fecha_publicacion_iso: "2026-10-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Autenticación", "Denegación de servicio - DoS - DDoS", "Sector energía", "Sector transporte", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-93474", "CVE-2026-95102", "CVE-2026-97212", "CVE-2026-97363"]
territorio: "Internacional"
identificador: "INCIBE-2026-689"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-montaapp-de-monta"
---


**INCIBE-CERT publicó el 2 de octubre de 2026 el aviso INCIBE-2026-689 de importancia crítica (5 sobre 5).**

## Recursos afectados

Todas las versiones de monta.app.

## Descripción

Un investigador anónimo ha informado sobre 4 vulnerabilidades: 1 de severidad crítica, 1 de severidad alta y 2 de severidad media que, en caso de ser explotadas, podrían permitir a un atacante suplantar estaciones de carga, obtener acceso administrativo no autorizado, acceder a información confidencial o interrumpir los servicios de carga mediante una denegación de servicio (DoS).

## Solución

Monta no ha publicado una versión corregida. El fabricante está aumentando progresivamente el uso de conexiones autenticadas y retirando el acceso no autenticado.

Se recomienda:

habilitar OCPP 1.6 Security Profile 2, que utiliza autenticación HTTP Basic sobre TLS;

limitar la exposición a Internet de las estaciones y los sistemas de control;

situar los dispositivos detrás de cortafuegos y separarlos de las redes corporativas;

utilizar una VPN actualizada cuando sea necesario disponer de acceso remoto.

Monta también ha implementado limitación de solicitudes y bloqueo automatizado de conexiones que presenten reconexiones rápidas, intentos de identificación por fuerza bruta o un volumen excesivo de comandos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-95102](https://www.cve.org/CVERecord?id=CVE-2026-95102) | Crítica | No | MONTA |
| [CVE-2026-97363](https://www.cve.org/CVERecord?id=CVE-2026-97363) | Alta | No | MONTA |
| [CVE-2026-97212](https://www.cve.org/CVERecord?id=CVE-2026-97212) | Media | No | MONTA |
| [CVE-2026-93474](https://www.cve.org/CVERecord?id=CVE-2026-93474) | Media | No | MONTA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-montaapp-de-monta).
