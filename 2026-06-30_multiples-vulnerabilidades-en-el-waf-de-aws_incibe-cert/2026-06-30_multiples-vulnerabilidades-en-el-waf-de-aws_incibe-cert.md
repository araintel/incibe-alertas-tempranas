---
titulo: "Múltiples vulnerabilidades en el WAF de AWS"
slug: "multiples-vulnerabilidades-en-el-waf-de-aws"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-30 00:00:00"
fecha_publicacion_iso: "2026-06-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Aviso", "Cloud", "Vulnerabilidad"]
cve: ["CVE-2026-13762", "CVE-2026-13763"]
territorio: "Internacional"
identificador: "INCIBE-2026-463"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-waf-de-aws"
---


**INCIBE-CERT publicó el 30 de junio de 2026 el aviso INCIBE-2026-463 de importancia alta (4 sobre 5).**

## Recursos afectados

AWS Application Load Balancer ([CVE-2026-13763](https://www.cve.org/CVERecord?id=CVE-2026-13763))

Amazon CloudFront ([CVE-2026-13762](https://www.cve.org/CVERecord?id=CVE-2026-13762))

## Descripción

AWS ha publicado 2 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante omitir reglas administradas por AWS WAF.

## Solución

[CVE-2026-13763](https://www.cve.org/CVERecord?id=CVE-2026-13763): este problema solo afecta a los grupos de destino HTTP/2 de ALB. Para solucionarlo, los clientes deben habilitar la configuración del grupo de destino "Inspeccionar después de datos suficientes" asociada a un balanceador de carga ALB.

[CVE-2026-13762](https://www.cve.org/CVERecord?id=CVE-2026-13762): este problema se solucionó en el servidor, no se requiere ninguna acción por parte del cliente.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-13763](https://www.cve.org/CVERecord?id=CVE-2026-13763) | Alta | Si | AWS |
| [CVE-2026-13762](https://www.cve.org/CVERecord?id=CVE-2026-13762) | Alta | Si | AWS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-waf-de-aws).
