---
titulo: "Múltiples vulnerabilidades en AirLink OS de Semtech"
slug: "multiples-vulnerabilidades-en-airlink-os-de-semtech"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Certificado", "Denegación de servicio - DoS - DDoS", "Escalada de privilegios", "Linux", "Router", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-118856", "CVE-2026-137266", "CVE-2026-138115", "CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-973"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-airlink-os-de-semtech"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-973 de importancia crítica (5 sobre 5).**

## Recursos afectados

AirLink OS anterior a 6.1.0.39 para el fallo de confianza en certificados. El fallo de autenticación afecta a esas mismas versiones cuando el equipo funciona en modo AMM.

AirLink OS desde 5.0.0 incluida hasta 6.1.0.39 excluida para el fallo del gestor de contenedores.

AirLink OS anterior a 6.2.0 para el fallo del núcleo Linux. Esto incluye la versión 6.1.0.39.

## Descripción

Semtech ha informado sobre 4 vulnerabilidades en AirLink OS, 2 de severidad crítica y 2 altas. Según el fallo y el acceso disponible, un atacante podría suplantar servicios a los que se conecta el router, obtener privilegios de administrador del sistema, modificar la configuración de equipos gestionados en modo AMM o provocar una caída del dispositivo y la exposición de datos de la memoria del núcleo.

## Solución

Actualizar a AirLink OS 6.2.0 o posterior para corregir las 4 vulnerabilidades. Si todavía no es posible instalarla, la versión 6.1.0.39 corrige los 3 fallos propios de AirLink OS. El fallo del núcleo Linux requiere la versión 6.2.0.

Hasta completar la actualización, restringir el acceso administrativo y los servicios TCP a redes de confianza. En modo AMM, limitar también el acceso a la red local y proteger el servidor de gestión. Para el fallo del núcleo, Semtech recomienda valorar el filtrado de paquetes IPv4 con opciones en el cortafuegos situado antes del equipo.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-118856](https://www.cve.org/CVERecord?id=CVE-2026-118856) | Crítica | No | SEMTECH |
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | SEMTECH |
| [CVE-2026-137266](https://www.cve.org/CVERecord?id=CVE-2026-137266) | Alta | No | SEMTECH |
| [CVE-2026-138115](https://www.cve.org/CVERecord?id=CVE-2026-138115) | Alta | No | SEMTECH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-airlink-os-de-semtech).
