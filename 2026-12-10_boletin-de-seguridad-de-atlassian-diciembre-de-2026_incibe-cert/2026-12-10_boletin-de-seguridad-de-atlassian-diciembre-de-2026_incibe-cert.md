---
titulo: "Boletín de seguridad de Atlassian: diciembre de 2026"
slug: "boletin-de-seguridad-de-atlassian-diciembre-de-2026"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-10 00:00:00"
fecha_publicacion_iso: "2026-12-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Apache", "Autenticación", "Código arbitrario", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Escalada de privilegios", "Inyección", "Java", "Librerías de Software", "OpenSSL", "Path Traversal", "RCE", "SSRF", "Virtualización"]
cve: ["CVE-2026-101296", "CVE-2026-101356", "CVE-2026-110879", "CVE-2026-47884", "CVE-2026-47890", "CVE-2026-59283", "CVE-2026-59313", "CVE-2026-65637", "CVE-2026-71290", "CVE-2026-75595", "CVE-2026-76183", "CVE-2026-78847", "CVE-2026-86246", "CVE-2026-92414"]
territorio: "Internacional"
identificador: "INCIBE-2026-1006"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-atlassian-diciembre-de-2026"
---


**INCIBE-CERT publicó el 10 de diciembre de 2026 el aviso INCIBE-2026-1006 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los intervalos incluyen las versiones inicial y final de cada rama.

Bamboo Data Center y Server, versiones 13.0.1–13.0.2, 12.1.0–12.1.14 (LTS), 12.0.0–12.0.5, 11.0.0–11.0.8, 10.2.0–10.2.27 (LTS).

Bitbucket Data Center y Server, versiones 10.5.0–10.5.2, 10.4.1–10.4.3, 10.3.0–10.3.2, 10.2.0–10.2.9 (LTS), 10.1.1–10.1.5, 10.0.0–10.0.2, 9.6.0–9.6.5, 9.5.0–9.5.2, 9.4.0–9.4.29 (LTS).

Confluence Data Center y Server, versiones 11.0.0–11.0.1, 10.2.0–10.2.20 (LTS), 10.1.0–10.1.2, 10.0.0–10.0.3, 9.5.0–9.5.4, 9.4.0–9.4.1, 9.3.0–9.3.2, 9.2.0–9.2.30 (LTS), 8.5.19–8.5.31 (LTS).

Crowd Data Center y Server, versiones 7.2.0–7.2.6 (LTS).

Fisheye y Crucible, versiones 4.9.0–4.9.16.

Jira Data Center y Server, versiones 11.3.0–11.3.14 (LTS), 11.2.0–11.2.1, 11.1.0–11.1.1, 11.0.0–11.0.1, 10.7.1–10.7.4, 10.6.0–10.6.1, 10.5.0–10.5.1, 10.4.0–10.4.1, 10.3.0–10.3.28 (LTS).

Jira Service Management Data Center y Server, versiones 11.3.0–11.3.14 (LTS), 11.2.0–11.2.1, 11.1.0–11.1.1, 11.0.0–11.0.1, 10.7.0–10.7.4, 10.6.0–10.6.1, 10.5.0–10.5.1, 10.4.0–10.4.1, 10.3.1–10.3.28 (LTS).

## Descripción

Atlassian ha publicado su boletín de diciembre de 2026 con 181 entradas de vulnerabilidades, 27 de severidad crítica en componentes de terceros y 154 altas. Las 27 entradas críticas corresponden a 14 CVE distintos, ya que una misma vulnerabilidad puede afectar a varios productos.

Según el componente y la configuración, un atacante podría ejecutar código, eludir controles de autenticación, acceder a información de otros usuarios o provocar una denegación de servicio. Por la forma en que sus productos utilizan esos componentes, Atlassian estima que el riesgo para sus clientes queda por debajo del nivel crítico.

## Solución

Atlassian recomienda actualizar a la última versión disponible o a una de las versiones corregidas que recoge su boletín de diciembre.

Bamboo Data Center. 13.0.3, 12.1.15 (LTS) o 10.2.28 (LTS).

Bitbucket Data Center. 10.5.3, 10.5.4, 10.2.10 (LTS) o 10.2.11 (LTS).

Confluence Data Center. 11.1.0, 10.2.22 (LTS), 10.2.23 (LTS) o 9.2.31 (LTS).

Crowd Data Center. 7.2.7 (LTS).

Fisheye y Crucible. 4.9.17.

Jira Data Center y Jira Service Management Data Center. 11.3.15 (LTS) o 10.3.29 (LTS).

Para las familias en las que las correcciones solo están disponibles en Data Center, las instalaciones de Server deben planificar la migración a una versión con soporte. Si la rama instalada no figura entre las corregidas, consultar las notas de la versión y elegir una rama compatible.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-110879](https://www.cve.org/CVERecord?id=CVE-2026-110879) | Crítica | No | ATLASSIAN |
| [CVE-2026-59313](https://www.cve.org/CVERecord?id=CVE-2026-59313) | Crítica | No | ATLASSIAN |
| [CVE-2026-65637](https://www.cve.org/CVERecord?id=CVE-2026-65637) | Crítica | No | ATLASSIAN |
| [CVE-2026-76183](https://www.cve.org/CVERecord?id=CVE-2026-76183) | Crítica | No | ATLASSIAN |
| [CVE-2026-75595](https://www.cve.org/CVERecord?id=CVE-2026-75595) | Crítica | No | ATLASSIAN |
| [CVE-2026-47890](https://www.cve.org/CVERecord?id=CVE-2026-47890) | Crítica | No | ATLASSIAN |
| [CVE-2026-92414](https://www.cve.org/CVERecord?id=CVE-2026-92414) | Crítica | No | ATLASSIAN |
| [CVE-2026-86246](https://www.cve.org/CVERecord?id=CVE-2026-86246) | Crítica | No | ATLASSIAN |
| [CVE-2026-78847](https://www.cve.org/CVERecord?id=CVE-2026-78847) | Crítica | No | ATLASSIAN |
| [CVE-2026-47884](https://www.cve.org/CVERecord?id=CVE-2026-47884) | Crítica | No | ATLASSIAN |
| [CVE-2026-71290](https://www.cve.org/CVERecord?id=CVE-2026-71290) | Crítica | No | ATLASSIAN |
| [CVE-2026-101296](https://www.cve.org/CVERecord?id=CVE-2026-101296) | Crítica | No | ATLASSIAN |
| [CVE-2026-101356](https://www.cve.org/CVERecord?id=CVE-2026-101356) | Crítica | No | ATLASSIAN |
| [CVE-2026-59283](https://www.cve.org/CVERecord?id=CVE-2026-59283) | Crítica | No | ATLASSIAN |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/boletin-de-seguridad-de-atlassian-diciembre-de-2026).
