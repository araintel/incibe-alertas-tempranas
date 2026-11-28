---
titulo: "Escritura fuera de límites en SDDC Manager de Broadcom"
slug: "escritura-fuera-de-limites-en-sddc-manager-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-28 00:00:00"
fecha_publicacion_iso: "2026-10-28T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-800"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-sddc-manager-de-broadcom"
---


**INCIBE-CERT publicó el 28 de octubre de 2026 el aviso INCIBE-2026-800 de importancia crítica (5 sobre 5).**

## Recursos afectados

VMware Cloud Foundation y VMware vSphere Foundation: SDDC Manager 9.1.1, 9.1.0 y 9.0.x.

VMware Cloud Foundation: SDDC Manager 5.2.x.

Broadcom considera crítico el impacto en SDDC Manager 9.1.1.x y alto en las versiones anteriores indicadas.

## Descripción

Khai Tran y Sylvie Mayer, de OpenAI Codex Security, han informado sobre una vulnerabilidad en Brotli, integrado en Node.js. Broadcom confirma que afecta a SDDC Manager y podría permitir ejecutar código arbitrario.

Existe explotación confirmada de Brotli, sin confirmación específica de ataques a SDDC Manager.

## Solución

Los parches permanecen pendientes. Aplicar las medidas temporales oficiales, previa copia de seguridad:

SDDC Manager 9.1.1.x: seguir KB460732, que bloquea cuerpos de peticiones Brotli en nginx y en el servicio de la interfaz.

SDDC Manager 5.2.4, 9.0.2 y 9.1.0: seguir KB460734, que deshabilita el descompresor Brotli utilizado por el servicio de la interfaz.

Completar las comprobaciones y reinicios indicados. Para otras versiones afectadas, confirmar la aplicabilidad con soporte. Consultar el boletín VMSA-2026-0008 para conocer la disponibilidad de correcciones definitivas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | Si | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-sddc-manager-de-broadcom).
