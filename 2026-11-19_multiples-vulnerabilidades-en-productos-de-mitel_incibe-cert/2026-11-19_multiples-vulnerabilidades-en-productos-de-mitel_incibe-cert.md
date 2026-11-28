---
titulo: "Múltiples vulnerabilidades en productos de Mitel"
slug: "multiples-vulnerabilidades-en-productos-de-mitel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-921"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-921 de importancia crítica (5 sobre 5).**

## Recursos afectados

OpenScape 4000: V11 R0.22 a V11 R2.11 y V10 R1.68 o anteriores. OpenScape 4000 Manager: V11 R0.22 a V11 R2.11 y V10 R1.34, R1.42, R1.54 y R1.68.

Productos afectados por Brotli: MiVoice Business hasta 10.6.0.7 (excepto MXeIII, CXII y AX), MiVoice Business Solution Virtual Instance hasta 2.1.0.9, OpenScape SBC hasta V11R3.4.4 y OpenScape Xpert hasta V9 R0.2.0.

Otros productos afectados por Brotli: MiCollab Advanced Messaging hasta 23.4, Mitel Performance Analytics hasta 3.6.3.313, OpenScape Alarm Response hasta V1.10, OpenScape SESAP hasta V2 R1.1.9, OpenScape Contact Center V12R0 a V12R0FR7 y OpenScape Endpoint Management hasta V1 R2.5.1.

## Descripción

Mitel ha publicado información sobre 4 vulnerabilidades, 3 de severidad crítica en OpenScape y 1 alta en la biblioteca Brotli. Los fallos de OpenScape podrían permitir a un atacante sin autenticar acceder a información sensible o ejecutar comandos. En los productos que procesen datos con la biblioteca Brotli vulnerable, su explotación podría interrumpir el servicio, divulgar información o permitir ejecutar código. No se ha confirmado explotación activa de Brotli en productos de Mitel.

## Solución

OpenScape 4000 y Manager. Actualizar a V11 R2.14 o posterior. Para V11 R1.26, aplicar PLT HF5. Mitel también ofrece parches para OpenScape 4000 desde V10 R0.28 hasta V11 R0.22 y para Manager desde V10 R1.34 hasta V11 R0.22. Si la actualización debe esperar, habilitar el acceso restringido de Security Mode según KB000129263.

Brotli, correcciones disponibles. Actualizar OpenScape SBC a V11R3.4.5 (KB000129100), aplicar a MiCollab Advanced Messaging el parche de KB000129143 y actualizar OpenScape Alarm Response a DAKS-IoT V2.00. Mitel ya ha actualizado los servicios Unify Phone y CloudLink.

Brotli, correcciones previstas. Mitel prevé publicar Performance Analytics 3.6.4, SESAP V2 R1.1.10 y Contact Center V12R0FR8. Para las medidas provisionales de SESAP y Contact Center, consultar KB000129034 y KB000129114 respectivamente.

Otros productos pendientes. Para MiVoice Business, su instancia virtual, OpenScape Xpert y Endpoint Management, consultar el estado de la corrección en MISA-2026-0010.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | Mitel |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel).
