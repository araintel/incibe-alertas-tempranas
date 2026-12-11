---
titulo: "Múltiples vulnerabilidades en HikCentral Professional de Hikvision"
slug: "multiples-vulnerabilidades-en-hikcentral-professional-de-hikvision"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-10 00:00:00"
fecha_publicacion_iso: "2026-12-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Control de acceso", "Copia seguridad - backup", "Escalada de privilegios", "Inyección", "Permisos", "RCE", "Sistemas de control industrial", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-57591", "CVE-2026-57592", "CVE-2026-57593", "CVE-2026-57594"]
territorio: "Internacional"
identificador: "INCIBE-2026-1003"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-hikcentral-professional-de-hikvision"
---


**INCIBE-CERT publicó el 10 de diciembre de 2026 el aviso INCIBE-2026-1003 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las versiones afectadas de HikCentral Professional dependen de la vulnerabilidad. Los intervalos incluyen ambos extremos.

Desde V2.0 hasta V3.1.1 para [CVE-2026-57591](https://www.cve.org/CVERecord?id=CVE-2026-57591) y [CVE-2026-57594](https://www.cve.org/CVERecord?id=CVE-2026-57594).

Desde V2.3.0 hasta V3.1.1 para [CVE-2026-57593](https://www.cve.org/CVERecord?id=CVE-2026-57593).

Desde V2.6.0 hasta V3.1.1 para [CVE-2026-57592](https://www.cve.org/CVERecord?id=CVE-2026-57592).

## Descripción

@quynv35 y @nhiephon, de Apex Orion, Panumas Malacharern, de PTT Digital Solutions, y Kowit Chantonoi han informado a Hikvision sobre 4 vulnerabilidades en HikCentral Professional, 3 de severidad crítica y 1 media. Un atacante remoto sin autenticar podría obtener permisos de administrador o ejecutar comandos arbitrarios a través de la función de copia de seguridad. Con credenciales válidas, también podría ejecutar comandos mediante el protocolo ISAPI. Un administrador con acceso local al servidor podría elevar sus privilegios a SYSTEM.

## Solución

Hikvision recomienda descargar e instalar el parche correspondiente a la versión instalada desde la página de descargas de HikCentral Professional. Si el parche no figura en el portal, debe solicitarse al servicio de asistencia técnica de Hikvision de la región correspondiente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-57591](https://www.cve.org/CVERecord?id=CVE-2026-57591) | Crítica | No | HIKVISION |
| [CVE-2026-57592](https://www.cve.org/CVERecord?id=CVE-2026-57592) | Crítica | No | HIKVISION |
| [CVE-2026-57593](https://www.cve.org/CVERecord?id=CVE-2026-57593) | Crítica | No | HIKVISION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-hikcentral-professional-de-hikvision).
