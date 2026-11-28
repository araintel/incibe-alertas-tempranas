---
titulo: "Múltiples vulnerabilidades en productos de Check Point"
slug: "multiples-vulnerabilidades-en-productos-de-check-point"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-09 00:00:00"
fecha_publicacion_iso: "2026-06-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Comunicaciones y redes", "Explotación", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-50751", "CVE-2026-50752"]
territorio: "Internacional"
identificador: "INCIBE-2026-406"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-check-point"
---


**INCIBE-CERT publicó el 9 de junio de 2026 el aviso INCIBE-2026-406 de importancia crítica (5 sobre 5).**

## Recursos afectados

Mobile Access / SSL VPN, Remote Access VPN, Spark Firewall y Security Gateways, Spark Firewall: R80.20.X (EOS), R80.40 (EOS), R81 (EOS), R81.10 (EOS), R81.10.X, R81.20, R82, R82.00.X, R82.10.

## Descripción

Check Point Research, tras realizar una investigación, ha publicado 2 vulnerabilidades: 1 de severidad crítica y otra alta que en caso de ser explotadas podrían permitir a un atacante establece una conexión VPN de acceso remoto sin una contraseña válida o interactuar de intermediario en las conexiones VPN de sitio a sitio.

## Solución

Check Point puede proporcionar una revisión (Hotfix) para R81.20, R82 y R82.10. Descargar la revisión correspondiente según lo indicado por el fabricante.

Para Security Gateway / Maestro Orchestrator / Security Group:

R82.10 Jumbo Hotfix Accumulator Take 19.

R82.10 Jumbo Hotfix Accumulator Take 6.

R82 Jumbo Hotfix Accumulator Take 103.

R82 Jumbo Hotfix Accumulator Take 91.

R81.20 Jumbo Hotfix Accumulator Take 141.

R81.20 Jumbo Hotfix Accumulator Take 127.

R81.20 Jumbo Hotfix Accumulator Take 120.

R81.20 Jumbo Hotfix Accumulator Take 113.

Para Check Point Spark Firewalls:

R82.00.10 Build 998002216 para Local Installation.

R82.00.10 Build 998002216 para Central Deployment en SmartConsole.

R82.00.10 Build 998002216 para SmartUpdate.

R81.10.17 Build 996004901 para Local Installation.

R81.10.17 Build 996004901 para Central Deployment en SmartConsole.

R81.10.17 Build 996004901 para SmartUpdate.

En caso de no poder actualizar la versión afectada, se recomienda revisar las medidas de mitigación descritas por el fabricante en su aviso oficial enlazado en las referencias.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-50751](https://www.cve.org/CVERecord?id=CVE-2026-50751) | Crítica | Si | Check Point |
| [CVE-2026-50752](https://www.cve.org/CVERecord?id=CVE-2026-50752) | Alta | No | Check Point |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-check-point).
