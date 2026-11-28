---
titulo: "Múltiples vulnerabilidades en productos VMware Tanzu de Broadcom"
slug: "multiples-vulnerabilidades-en-productos-vmware-tanzu-de-broadcom"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-24 00:00:00"
fecha_publicacion_iso: "2026-11-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cloud", "Código arbitrario", "Confidencialidad", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Escalada de privilegios", "Integridad", "PHP", "RCE", "VMware", "Vulnerabilidad"]
cve: ["CVE-2026-111497", "CVE-2026-115560", "CVE-2026-126714", "CVE-2026-129182", "CVE-2026-129289", "CVE-2026-129474", "CVE-2026-129481", "CVE-2026-129496"]
territorio: "Internacional"
identificador: "INCIBE-2026-943"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-vmware-tanzu-de-broadcom"
---


**INCIBE-CERT publicó el 24 de noviembre de 2026 el aviso INCIBE-2026-943 de importancia crítica (5 sobre 5).**

## Recursos afectados

PHP: PHP Buildpack v2 anterior a 5.0.18, PHP cloud native buildpack v3 hasta 6.4.2, Extended App Support hasta 1.2.14 y Decoupled Stack 1.0.10. La exposición de cada aplicación depende de su versión de PHP y de las funciones habilitadas.

Brotli: Elastic Application Runtime, Resource Segment, Decoupled Stack, Extended App Support, stemcells Ubuntu Jammy, Concourse, Tanzu Hub, Foundation Core, dispositivos de evaluación de Tanzu Platform y Kubernetes Resource Segment.

Brotli también afecta a determinados componentes de los servicios de datos de nivel 2, Greenplum Text en Kubernetes, Tanzu Kubernetes Grid Integrated Edition, VMware Tanzu Valkey y VMware Tanzu Greenplum. El fallo requiere que el proceso descomprima datos Brotli que pueda suministrar un tercero.

## Descripción

Broadcom ha publicado 2 boletines que reúnen 19 vulnerabilidades en componentes PHP y Brotli incorporados a VMware Tanzu: 8 de severidad crítica, 4 altas, 6 medias y 1 sin puntuación en el boletín. Su explotación podría permitir ejecutar código en el proceso que atiende la aplicación o descomprime los datos. Entre los efectos de los demás fallos figuran la interrupción del servicio, la elevación local de privilegios y la exposición de información.

## Solución

Productos que incorporan PHP:

Actualizar PHP Buildpack v2 a 5.0.18. Para PHP cloud native buildpack v3, Broadcom identifica 6.4.3 y 6.4.4 como versiones corregidas.

Actualizar Extended App Support a 1.2.15 o 1.2.16. Para Decoupled Stack, utilizar 1.1.5 o 1.1.6. Estas versiones de Decoupled Stack ya no incluyen los buildpacks PHP.

Comprobar la versión de PHP utilizada por la aplicación tras volver a desplegarla. Las versiones corregidas del intérprete son 8.2.36, 8.3.37, 8.4.28 y 8.5.13, según la rama.

Productos que incorporan Brotli:

Elastic Application Runtime y Resource Segment: 11.0.2, 10.4.8 o 10.2.18+LTS-T, según la rama. Kubernetes Resource Segment: 11.0.2.

Decoupled Stack: 1.1.4. Extended App Support: 1.2.11. Si el despliegue también incorpora PHP vulnerable, utilizar las versiones posteriores indicadas en el bloque anterior.

Stemcells Ubuntu Jammy, Jammy FIPS y Jammy Azure Light: 1.9056. Concourse: 8.3.3+LTS-T.

Tanzu Hub: Europa 11.0.1 o Doppler 10.4.7. Foundation Core (Ops Manager): 3.1.17, 3.3.8 u 11.0.1, según la rama.

Dispositivos de evaluación de Tanzu Platform: 11.0.1. Componentes afectados de los servicios de datos de nivel 2: 11.0.1. Greenplum Text en Kubernetes: 1.0.1.

Tanzu Kubernetes Grid Integrated Edition: 1.26.4 o 1.25.4. VMware Tanzu Valkey: 3.6.1, con Persistence 1.2.10. VMware Tanzu Greenplum: 7.9.1.

Si la plataforma no necesita descomprimir contenido Brotli, Broadcom recomienda deshabilitar temporalmente la codificación br en el balanceador situado delante de ella. Tras aplicar el parche, reiniciar los procesos o volver a desplegar las aplicaciones para que carguen la biblioteca corregida.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-115560](https://www.cve.org/CVERecord?id=CVE-2026-115560) | Crítica | No | BROADCOM |
| [CVE-2026-126714](https://www.cve.org/CVERecord?id=CVE-2026-126714) | Crítica | No | BROADCOM |
| [CVE-2026-129182](https://www.cve.org/CVERecord?id=CVE-2026-129182) | Crítica | No | BROADCOM |
| [CVE-2026-129289](https://www.cve.org/CVERecord?id=CVE-2026-129289) | Crítica | No | BROADCOM |
| [CVE-2026-129474](https://www.cve.org/CVERecord?id=CVE-2026-129474) | Crítica | No | BROADCOM |
| [CVE-2026-129481](https://www.cve.org/CVERecord?id=CVE-2026-129481) | Crítica | No | BROADCOM |
| [CVE-2026-129496](https://www.cve.org/CVERecord?id=CVE-2026-129496) | Crítica | No | BROADCOM |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | BROADCOM |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-vmware-tanzu-de-broadcom).
