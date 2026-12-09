---
titulo: "Múltiples vulnerabilidades en productos de Siemens"
slug: "multiples-vulnerabilidades-en-productos-de-siemens"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Android", "Código arbitrario", "Comunicaciones y redes", "Confidencialidad", "Control de acceso", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Disponibilidad", "Divulgación de información", "Escalada de privilegios", "Integridad", "iOS", "Java", "Linux", "Path Traversal", "PLC", "RCE", "SCADA"]
cve: ["CVE-2026-101194", "CVE-2026-103861", "CVE-2026-103862", "CVE-2026-114938", "CVE-2026-121004", "CVE-2026-121005", "CVE-2026-121879", "CVE-2026-133110", "CVE-2026-135681", "CVE-2026-136161", "CVE-2026-136162", "CVE-2026-2648", "CVE-2026-33859", "CVE-2026-33860", "CVE-2026-4455", "CVE-2026-6305", "CVE-2026-6306", "CVE-2026-6361", "CVE-2026-81572", "CVE-2026-81573", "CVE-2026-81574", "CVE-2026-81575", "CVE-2026-81576", "CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-1002"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-siemens"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-1002 de importancia crítica (5 sobre 5).**

## Recursos afectados

debsbom, versiones anteriores a V0.11.0.

SIMATIC Drive Controller CPU 1504D TF y 1507D TF, todas las versiones.

SIMATIC ET 200SP Open Controller CPU 1515SP PC, PC2 y PC3, incluidas las variantes SIPLUS, todas las versiones afectadas indicadas por el fabricante.

SIMATIC S7-1200 G2 CPU 1212C, 1212FC, 1214C y 1214FC, versiones anteriores a V4.2.

SIMATIC S7-1500 CPU, incluidas las CPU ET 200 relacionadas y las variantes SIPLUS, todas las versiones o versiones anteriores a V4.2, dependiendo del modelo y la vulnerabilidad.

SIMATIC S7-1500 Software Controller V2, V3 y V4, todas las versiones afectadas.

SIMATIC S7-PLCSIM V16, V17, V18, V19, V20 y V21, todas las versiones.

SIMATIC S7-PLCSIM Advanced V6, V7 y V8, y las versiones anteriores a V9.0 indicadas por el fabricante.

SINUMERIK ONE, todas las versiones.

Polarion V2506, versiones anteriores a V2506.2512 o V2506.2610, dependiendo de la vulnerabilidad.

SENTRON 7KT PAC1261 Data Manager, todas las versiones.

COMOS, versiones anteriores a V10.6.2.

Tecnomatix Plant Simulation V2504, versiones anteriores a V2504.0021.

Tecnomatix Plant Simulation V2606, versiones anteriores a V2606.0008.

Private Mendix Platform V1.24, V2.8.0 y V2.8.1.

Building X Access para Android e iOS, versiones anteriores a V2.3.2.

SCALANCE LPE9403 (6GK5998-3GS00-2AC2) y LPE9423 (6GK5998-3GS10-2AC2), todas las versiones.

SIMATIC PCS neo V5.0 y V6.0, todas las versiones, y V7.0, versiones anteriores a V7.0.1.

SIMATIC WinCC OA V3.19, versiones anteriores a V3.19.27.

SIMATIC WinCC OA V3.20, versiones anteriores a V3.20.17.1.

SIMATIC WinCC OA V3.21, versiones anteriores a V3.21.7.

SIMIT OTS V2510 y SIMIT V11, todas las versiones.

Se recomienda consultar los avisos SSA-100665, SSA-289944 y SSA-339744 para identificar las referencias concretas de los controladores afectados y sus respectivas versiones de firmware.

## Descripción

Siemens ha publicado 13 avisos de seguridad que recogen 32 vulnerabilidades, 2 de severidad crítica, 22 altas, 6 medias y 2 bajas. La explotación de estas vulnerabilidades podría permitir a un atacante ejecutar código arbitrario, acceder y modificar archivos sin autorización, obtener información sensible, elevar privilegios, alterar variables de los controladores industriales o provocar una condición de denegación de servicio.

## Solución

Siemens recomienda aplicar las siguientes actualizaciones y medidas de mitigación, dependiendo del producto afectado:

debsbom: actualizar a la versión V0.11.0 o posterior.

SIMATIC S7-1200 G2, S7-1500 y CPU ET 200: actualizar el firmware a V4.2 o posterior en los modelos para los que Siemens indica esta corrección en el boletín correspondiente.

SIMATIC S7-PLCSIM Advanced: actualizar a V9.0 o posterior, cuando corresponda.

Polarion V2506: actualizar a V2506.2610 o posterior para corregir las 5 vulnerabilidades.

COMOS: actualizar a V10.6.2 o posterior y abrir únicamente documentos PDF procedentes de fuentes de confianza, recibidos mediante canales seguros.

Tecnomatix Plant Simulation: actualizar a V2504.0021 o V2606.0008, según la rama instalada, o a una versión posterior.

Private Mendix Platform: obtener las imágenes base actualizadas del entorno de ejecución desde el registro Private Cloud Registry (private-cloud.registry.mendix.com/app-building-blocks) para V1.24 y V2.8.0, y desde el registro OCI (registry.mendix.com/private-cloud/app-building-blocks) para V2.8.1.

Building X Access: actualizar la aplicación para Android e iOS a V2.3.2 o posterior.

SIMATIC PCS neo V7.0: actualizar a V7.0.1 o posterior.

SIMATIC WinCC OA: actualizar a V3.19.27, V3.20.17.1 o V3.21.7, según la rama instalada, o a una versión posterior.

SIMIT OTS V2510 y SIMIT V11: descargar e instalar WIBU CodeMeter User Runtime 8.41a.

Para los productos que todavía no disponen de una actualización o como medida adicional de protección, Siemens recomienda:

SENTRON 7KT PAC1261 Data Manager: utilizar el dispositivo exclusivamente dentro de una zona de red controlada y restringir las conexiones a servicios de confianza.

SICAM FCM Configurator: proteger el acceso a la red mediante cortafuegos, segmentación y conexiones VPN, siguiendo las recomendaciones de seguridad del fabricante.

SCALANCE LPE9403 y LPE9423: configurar el protocolo DCP en modo de solo lectura, siguiendo las instrucciones del fabricante. Siemens indica que este modo también se activa automáticamente después del primer inicio de sesión.

En los controladores afectados, evitar habilitar el servicio PUT/GET y utilizar el bloque de función BR…

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | SIEMENS |
| [CVE-2026-121879](https://www.cve.org/CVERecord?id=CVE-2026-121879) | Crítica | No | SIEMENS |
| [CVE-2026-136161](https://www.cve.org/CVERecord?id=CVE-2026-136161) | Alta | No | SIEMENS |
| [CVE-2026-136162](https://www.cve.org/CVERecord?id=CVE-2026-136162) | Alta | No | SIEMENS |
| [CVE-2026-133110](https://www.cve.org/CVERecord?id=CVE-2026-133110) | Alta | No | SIEMENS |
| [CVE-2026-135681](https://www.cve.org/CVERecord?id=CVE-2026-135681) | Alta | No | SIEMENS |
| [CVE-2026-33859](https://www.cve.org/CVERecord?id=CVE-2026-33859) | Alta | No | SIEMENS |
| [CVE-2026-33860](https://www.cve.org/CVERecord?id=CVE-2026-33860) | Alta | No | SIEMENS |
| [CVE-2026-103861](https://www.cve.org/CVERecord?id=CVE-2026-103861) | Alta | No | SIEMENS |
| [CVE-2026-103862](https://www.cve.org/CVERecord?id=CVE-2026-103862) | Alta | No | SIEMENS |
| [CVE-2026-2648](https://www.cve.org/CVERecord?id=CVE-2026-2648) | Alta | No | SIEMENS |
| [CVE-2026-4455](https://www.cve.org/CVERecord?id=CVE-2026-4455) | Alta | No | SIEMENS |
| [CVE-2026-6305](https://www.cve.org/CVERecord?id=CVE-2026-6305) | Alta | No | SIEMENS |
| [CVE-2026-6306](https://www.cve.org/CVERecord?id=CVE-2026-6306) | Alta | No | SIEMENS |
| [CVE-2026-6361](https://www.cve.org/CVERecord?id=CVE-2026-6361) | Alta | No | SIEMENS |
| [CVE-2026-121004](https://www.cve.org/CVERecord?id=CVE-2026-121004) | Alta | No | SIEMENS |
| [CVE-2026-121005](https://www.cve.org/CVERecord?id=CVE-2026-121005) | Alta | No | SIEMENS |
| [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) | Alta | No | SIEMENS |
| [CVE-2026-101194](https://www.cve.org/CVERecord?id=CVE-2026-101194) | Alta | No | SIEMENS |
| [CVE-2026-81572](https://www.cve.org/CVERecord?id=CVE-2026-81572) | Alta | No | SIEMENS |
| [CVE-2026-81573](https://www.cve.org/CVERecord?id=CVE-2026-81573) | Alta | No | SIEMENS |
| [CVE-2026-81574](https://www.cve.org/CVERecord?id=CVE-2026-81574) | Alta | No | SIEMENS |
| [CVE-2026-81575](https://www.cve.org/CVERecord?id=CVE-2026-81575) | Alta | No | SIEMENS |
| [CVE-2026-81576](https://www.cve.org/CVERecord?id=CVE-2026-81576) | Alta | No | SIEMENS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-siemens).
