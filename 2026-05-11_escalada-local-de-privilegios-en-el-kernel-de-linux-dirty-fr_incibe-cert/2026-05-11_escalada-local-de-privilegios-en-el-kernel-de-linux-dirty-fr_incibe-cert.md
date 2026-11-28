---
titulo: "Escalada local de privilegios en el kernel de Linux, Dirty Frag"
slug: "escalada-local-de-privilegios-en-el-kernel-de-linux-dirty-frag"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-11 00:00:00"
fecha_publicacion_iso: "2026-05-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Linux", "Vulnerabilidad"]
cve: ["CVE-2026-43284", "CVE-2026-43500"]
territorio: "Internacional"
identificador: "INCIBE-2026-336"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-local-de-privilegios-en-el-kernel-de-linux-dirty-frag"
---


**INCIBE-CERT publicó el 11 de mayo de 2026 el aviso INCIBE-2026-336 de importancia alta (4 sobre 5).**

## Recursos afectados

Al menos las siguientes distribuciones de Linux desde versiones de 2017 hasta la actualidad:

Ubuntu;

RHEL;

openSUSE Tumbleweed;

CentOS Stream;

AlmaLinux;

Fedora.

El las últimas versiones en las que han sido probadas son:

Ubuntu 24.04.4, 6.17.0-23-generic;

RHEL 10.1, 6.12.0-124.49.1.el10_1.x86_64;

openSUSE Tumbleweed, 7.0.2-1-default;

CentOS Stream 10, 6.12.0-224.el10.x86_64;

AlmaLinux 10, 6.12.0-124.52.3.el10_1.x86_64;

Fedora 44, 6.19.14-300.fc44.x86_64.

## Descripción

Hyunwoo Kim (@v4bel) ha descubierto dos vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir obtener privilegios de root en la mayoría de las principales distribuciones de Linux, incluidas Ubuntu, RHEL, Fedora, AlmaLinux y CentOS Stream.

## Solución

Los problemas están parcheados en las líneas principales (mainline) de Linux:

Para la vulnerabilidad [CVE-2026-43284](https://www.cve.org/CVERecord?id=CVE-2026-43284): f4c50a4034e6.;

Para la vulnerabilidad [CVE-2026-43500](https://www.cve.org/CVERecord?id=CVE-2026-43500): aa54b1d27fe0..

Como medida de mitigación se recomienda utilizar el siguiente comando para eliminar los módulos en los que se produce esta vulnerabilidad y limpiar la caché de la página:

sh -c "printf 'install esp4 /bin/false\ninstall esp6 /bin/false\ninstall rxrpc /bin/false\n' > /etc/modprobe.d/dirtyfrag.conf; rmmod esp4 esp6 rxrpc 2>/dev/null; echo 3 > /proc/sys/vm/drop_caches; true"

Al menos para distribuciones Ubuntu, también puede seguir los pasos indicados por la distribución y que puede consultar en los enlaces de las referencias.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-43284](https://www.cve.org/CVERecord?id=CVE-2026-43284) | Alta | Si | Linux |
| [CVE-2026-43500](https://www.cve.org/CVERecord?id=CVE-2026-43500) | Alta | Si | Linux |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-local-de-privilegios-en-el-kernel-de-linux-dirty-frag).
