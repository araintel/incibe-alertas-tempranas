---
titulo: "Múltiples vulnerabilidades en el núcleo de Linux"
slug: "multiples-vulnerabilidades-en-el-nucleo-de-linux"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-23 00:00:00"
fecha_publicacion_iso: "2026-11-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Intercambio de archivos", "Linux", "Sistema operativo", "Vulnerabilidad"]
cve: ["CVE-2026-99362", "CVE-2026-99385", "CVE-2026-99590"]
territorio: "Internacional"
identificador: "INCIBE-2026-935"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-nucleo-de-linux"
---


**INCIBE-CERT publicó el 23 de noviembre de 2026 el aviso INCIBE-2026-935 de importancia crítica (5 sobre 5).**

## Recursos afectados

Servidor NFS del núcleo de Linux, desde la versión 3.16, en sistemas que prestan servicio NFSv4 con sesiones.

Cliente SMB del núcleo de Linux, desde la versión 3.8, en sistemas que montan recursos compartidos SMB.

Cliente Ceph del núcleo de Linux, desde la versión 3.19, en sistemas que utilizan el sistema de archivos CephFS.

La afectación termina en una versión que incorpore la corrección del componente. En núcleos distribuidos por terceros, la versión del paquete puede diferir porque el proveedor puede haber incorporado el parche a una versión anterior.

## Descripción

Xin Liu ha informado sobre un desbordamiento en el cliente SMB. El proyecto Linux ha corregido este fallo y otros 2 en el servidor NFS y el cliente Ceph, con un total de 3 vulnerabilidades de severidad crítica. Su explotación podría corromper la memoria del núcleo e interrumpir el funcionamiento del sistema. En el caso del servidor NFS, también podría permitir la ejecución de código.

## Solución

Instalar el núcleo corregido de la distribución y reiniciar con él. En las ramas estables del proyecto Linux, las siguientes versiones ya incorporan las 3 correcciones:

5.10.275, 5.15.226, 6.1.193 y 6.6.163, cada una en su rama.

6.12.118, 6.18.64 y 7.3.5, cada una en su rama.

En las ramas 6.12, 6.18 y 7.3, las versiones 6.12.117, 6.18.61 y 7.3.2 ya corrigen NFS y SMB. Para cubrir también Ceph hay que alcanzar la versión indicada en la lista. Tras el reinicio, comprobar con uname -r que el núcleo en ejecución corresponde al paquete actualizado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-99362](https://www.cve.org/CVERecord?id=CVE-2026-99362) | Crítica | No | LINUX |
| [CVE-2026-99385](https://www.cve.org/CVERecord?id=CVE-2026-99385) | Crítica | No | LINUX |
| [CVE-2026-99590](https://www.cve.org/CVERecord?id=CVE-2026-99590) | Crítica | No | LINUX |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-el-nucleo-de-linux).
