---
titulo: "Múltiples vulnerabilidades en NGINX"
slug: "multiples-vulnerabilidades-en-nginx"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-19 00:00:00"
fecha_publicacion_iso: "2026-06-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-11311", "CVE-2026-32682", "CVE-2026-42055", "CVE-2026-42530", "CVE-2026-48142", "CVE-2026-50107"]
territorio: "Internacional"
identificador: "INCIBE-2026-444"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-nginx"
---


**INCIBE-CERT publicó el 19 de junio de 2026 el aviso INCIBE-2026-444 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los siguientes productos:

NGINX Plus;

NGINX Open Source;

NGINX Instance Manager;

F5 WAF for NGINX;

NGINX App Protect WAF;

F5 DoS for NGINX;

NGINX App Protect DoS;

NGINX Gateway Fabric;

NGINX Ingress Controller.

Para conocer las versiones afectadas por las vulnerabilidades, consultar los enlaces de las referencias. En dichos enlaces únicamente se muestran las versiones con soporte; las versiones que ya carecen de él no han sido testeadas.

## Descripción

F5 ha publicado una notificación de seguridad fuera de ciclo donde informa de 6 vulnerabilidades, 2 de severidad crítica, 3 alta y 1 media. En caso de ser explotadas podrían forzar el reinicio del dispositivo, la ejecución de código en remoto o lograr la revelación de memoria.

## Solución

Según el producto y la versión afectada, y en la medida de lo posible, actualizar el producto al parche desarrollado por el fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-42055](https://www.cve.org/CVERecord?id=CVE-2026-42055) | Crítica | No | F5 |
| [CVE-2026-42530](https://www.cve.org/CVERecord?id=CVE-2026-42530) | Crítica | No | F5 |
| [CVE-2026-50107](https://www.cve.org/CVERecord?id=CVE-2026-50107) | Alta | No | F5 |
| [CVE-2026-32682](https://www.cve.org/CVERecord?id=CVE-2026-32682) | Alta | No | F5 |
| [CVE-2026-11311](https://www.cve.org/CVERecord?id=CVE-2026-11311) | Alta | No | F5 |
| [CVE-2026-48142](https://www.cve.org/CVERecord?id=CVE-2026-48142) | Media | No | F5 |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-nginx).
