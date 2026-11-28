---
titulo: "Validación incorrecta del origen en Remote Support de BeyondTrust"
slug: "validacion-incorrecta-del-origen-en-remote-support-de-beyondtrust"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-19 00:00:00"
fecha_publicacion_iso: "2026-10-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-102764"]
territorio: "Internacional"
identificador: "INCIBE-2026-757"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-del-origen-en-remote-support-de-beyondtrust"
---


**INCIBE-CERT publicó el 19 de octubre de 2026 el aviso INCIBE-2026-757 de importancia crítica (5 sobre 5).**

## Recursos afectados

BeyondTrust Remote Support, todas las versiones hasta la 26.2.3, inclusive.

## Descripción

BeyondTrust ha publicado una vulnerabilidad crítica que podría permitir a un atacante remoto no autenticado realizar operaciones sobre archivos del dispositivo afectado.

BeyondTrust confirmó que la vulnerabilidad fue explotada como zero-day el 29 de agosto de 2026 contra una instancia alojada y una instalación autoalojada de Remote Support. En la actualización de su blog del 16 de octubre, indicó que no tenía constancia de actividad del actor posterior a agosto.

## Solución

En las instalaciones autoalojadas, aplicar el parche BT26-05-RS a Remote Support. El parche está disponible para las versiones 24.3.1 a 26.2.3. Si las actualizaciones automáticas no están habilitadas, debe aplicarse manualmente desde la interfaz del dispositivo.

Las instalaciones anteriores a la versión 24.3.1 deben actualizarse primero a una versión posterior compatible para poder instalar el parche.

BeyondTrust aplicó la corrección a todos los clientes de Remote Support SaaS el 9 de octubre de 2026.

Como medida de precaución, BeyondTrust también recomienda aplicar el parche a las instalaciones autoalojadas de Privileged Remote Access. Aunque el producto comparte código, las pruebas internas del fabricante no identificaron una forma de explotar allí esta vulnerabilidad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-102764](https://www.cve.org/CVERecord?id=CVE-2026-102764) | Crítica | Sí | BEYONDTRUST |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/validacion-incorrecta-del-origen-en-remote-support-de-beyondtrust).
