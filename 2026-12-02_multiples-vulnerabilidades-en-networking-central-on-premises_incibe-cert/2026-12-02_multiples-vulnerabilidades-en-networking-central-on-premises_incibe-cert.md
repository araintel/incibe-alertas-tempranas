---
titulo: "Múltiples vulnerabilidades en Networking Central On-Premises de HPE"
slug: "multiples-vulnerabilidades-en-networking-central-on-premises-de-hpe"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Escalada de privilegios", "Inyección", "Redes", "SSRF", "Vulnerabilidad"]
cve: ["CVE-2026-137285", "CVE-2026-137286", "CVE-2026-137287", "CVE-2026-137288", "CVE-2026-137289", "CVE-2026-137290", "CVE-2026-137291", "CVE-2026-137292", "CVE-2026-137293", "CVE-2026-137294", "CVE-2026-137295", "CVE-2026-137296"]
territorio: "Internacional"
identificador: "INCIBE-2026-974"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-networking-central-premises-de-hpe"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-974 de importancia crítica (5 sobre 5).**

## Recursos afectados

HPE Networking Central On-Premises (COP) 2.5.8.12 y versiones anteriores. HPE recomienda migrar las instalaciones que hayan superado su periodo de soporte a una versión mantenida.

## Descripción

HPE Networking ha informado sobre 21 vulnerabilidades en Central On-Premises, 12 de severidad crítica, 8 altas y 1 media. Su explotación podría permitir a un atacante sin autenticar obtener el control administrativo de la plataforma, acceder a información sensible o modificar la configuración de los dispositivos gestionados. Otros fallos permitirían a un usuario con permisos limitados elevar sus privilegios o interrumpir servicios internos.

## Solución

Actualizar HPE Networking Central On-Premises a la versión 2.5.8.13 o posterior, disponible en el portal de soporte de HPE Networking.

Mientras se aplica la actualización, restringir las interfaces de administración web y de línea de comandos a una VLAN de gestión dedicada o mediante políticas de cortafuegos. Registrar las actividades de los usuarios para poder revisar los accesos y cambios.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-137285](https://www.cve.org/CVERecord?id=CVE-2026-137285) | Crítica | No | HPE |
| [CVE-2026-137286](https://www.cve.org/CVERecord?id=CVE-2026-137286) | Crítica | No | HPE |
| [CVE-2026-137287](https://www.cve.org/CVERecord?id=CVE-2026-137287) | Crítica | No | HPE |
| [CVE-2026-137288](https://www.cve.org/CVERecord?id=CVE-2026-137288) | Crítica | No | HPE |
| [CVE-2026-137289](https://www.cve.org/CVERecord?id=CVE-2026-137289) | Crítica | No | HPE |
| [CVE-2026-137290](https://www.cve.org/CVERecord?id=CVE-2026-137290) | Crítica | No | HPE |
| [CVE-2026-137291](https://www.cve.org/CVERecord?id=CVE-2026-137291) | Crítica | No | HPE |
| [CVE-2026-137292](https://www.cve.org/CVERecord?id=CVE-2026-137292) | Crítica | No | HPE |
| [CVE-2026-137293](https://www.cve.org/CVERecord?id=CVE-2026-137293) | Crítica | No | HPE |
| [CVE-2026-137294](https://www.cve.org/CVERecord?id=CVE-2026-137294) | Crítica | No | HPE |
| [CVE-2026-137295](https://www.cve.org/CVERecord?id=CVE-2026-137295) | Crítica | No | HPE |
| [CVE-2026-137296](https://www.cve.org/CVERecord?id=CVE-2026-137296) | Crítica | No | HPE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-networking-central-premises-de-hpe).
