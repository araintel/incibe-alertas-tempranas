---
titulo: "Restricción insuficiente de intentos de autenticación en productos de MikroTik"
slug: "restriccion-insuficiente-de-intentos-de-autenticacion-en-productos-de-mikrotik"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-29 00:00:00"
fecha_publicacion_iso: "2026-07-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Ataque de Fuerza Bruta", "Autenticación", "Comercio", "Comunicaciones y redes", "Router", "Sector servicios TIC", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-16347"]
territorio: "Internacional"
identificador: "INCIBE-2026-515"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/restriccion-insuficiente-de-intentos-de-autenticacion-en-productos-de-mikrotik"
---


**INCIBE-CERT publicó el 29 de julio de 2026 el aviso INCIBE-2026-515 de importancia alta (4 sobre 5).**

## Recursos afectados

RouterOS: todas las versiones;

Cloud Hosted Router (CHR): todas las versiones.

## Descripción

Andre Santos ha reportado a CISA una vulnerabilidad de severidad alta en MikroTik que, en caso de ser explotada, podría permitir a un atacante realizar ataques de fuerza bruta destinados a obtener credenciales válidas y acceder sin autorización a los servicios de administración del dispositivo.

## Solución

En el momento de la publicación del aviso, MikroTik no ha publicado una actualización que corrija la vulnerabilidad. Como medidas de mitigación, el fabricante recomienda:

evitar exponer la API directamente a redes públicas y proteger su acceso mediante una VPN u otra capa adicional de seguridad;

configurar el parámetro unsuccessful-attempt time range para los servicios de gestión, incluida la API, cuando esta funcionalidad esté disponible;

realizar la configuración inicial del dispositivo únicamente desde una red de confianza (LAN);

restringir el acceso a los servicios de administración desde redes no confiables;

aplicar reglas de cortafuegos que limiten el acceso a dichos servicios;

utilizar contraseñas largas, aleatorias y robustas, manteniendo la contraseña generada por defecto o sustituyéndola por otra de complejidad equivalente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-16347](https://www.cve.org/CVERecord?id=CVE-2026-16347) | Alta | No | MikroTik |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/restriccion-insuficiente-de-intentos-de-autenticacion-en-productos-de-mikrotik).
