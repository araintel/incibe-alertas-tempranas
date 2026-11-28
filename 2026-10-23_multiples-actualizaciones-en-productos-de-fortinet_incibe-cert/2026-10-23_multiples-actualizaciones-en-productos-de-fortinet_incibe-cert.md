---
titulo: "Múltiples actualizaciones en productos de Fortinet"
slug: "multiples-actualizaciones-en-productos-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-23 00:00:00"
fecha_publicacion_iso: "2026-10-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Vulnerabilidad"]
cve: []
territorio: "Internacional"
identificador: "INCIBE-2026-779"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-actualizaciones-en-productos-de-fortinet"
---


**INCIBE-CERT publicó el 23 de octubre de 2026 el aviso INCIBE-2026-779 de importancia crítica (5 sobre 5).**

## Recursos afectados

FortiOS: 8.0.0–8.0.1; 7.6.0–7.6.7; 7.4.0–7.4.12; 7.2.0–7.2.13.

FortiManager y FortiAnalyzer: 8.0.0–8.0.1; 7.6.0–7.6.7; 7.4.0–7.4.11; 7.2.0–7.2.12.

FortiMail: 8.0.0–8.0.1; 7.6.0–7.6.6; 7.4.0–7.4.8; 7.2.0–7.2.9.

FortiAuthenticator: 8.0.0–8.0.3; 6.6.0–6.6.10.

El anuncio también contempla FortiSASE, FortiManager Cloud y despliegues en nubes públicas, sin especificar versiones.

## Descripción

[AVISO PRELIMINAR]

Fortinet ha anunciado actualizaciones que corrigen vulnerabilidades críticas y altas identificadas mediante pruebas asistidas por inteligencia artificial. Recomienda priorizar los dispositivos expuestos a Internet.

## Solución

Actualizar a las siguientes versiones corregidas o posteriores de cada rama:

FortiOS: 8.0.2; 7.6.8; 7.4.13; 7.2.14.

FortiManager y FortiAnalyzer: 8.0.2; 7.6.8; 7.4.12; 7.2.13.

FortiMail: 8.0.2; 7.6.7; 7.4.9. La rama 7.2 requiere migrar a una rama corregida.

FortiAuthenticator: 8.0.4; 6.6.11.

FortiSASE tiene anunciada una actualización automática. FortiManager Cloud puede requerir actualización manual; en nubes públicas, seguir el procedimiento del proveedor.

Guardar una copia de la configuración antes de actualizar. Mientras tanto, restringir la administración a IP de confianza, aplicar MFA y evitar la exposición de FortiManager a Internet.

Consultar las indicaciones del fabricante.

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-actualizaciones-en-productos-de-fortinet).
