---
titulo: "Escalada de privilegios a nivel local en el kernel de Linux"
slug: "escalada-de-privilegios-a-nivel-local-en-el-kernel-de-linux"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-15 00:00:00"
fecha_publicacion_iso: "2026-05-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Escalada de privilegios", "Explotación", "Linux", "Vulnerabilidad"]
cve: ["CVE-2026-46300"]
territorio: "Internacional"
identificador: "INCIBE-2026-357"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-nivel-local-en-el-kernel-de-linux"
---


**INCIBE-CERT publicó el 15 de mayo de 2026 el aviso INCIBE-2026-357 de importancia alta (4 sobre 5).**

## Recursos afectados

Subsistema XFRM ESP-in-TCP del Kernel de Linux.

## Descripción

Se ha reportado una vulnerabilidad de severidad alta, cuya explotación podría permitir a un atacante...

## Solución

La estrategia de mitigación es equivalente a la de Dirty Frag: evaluar la desactivación de los módulos del Kernel esp4, esp6 y rxrpc.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300) | Alta | Si | LINUX |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escalada-de-privilegios-nivel-local-en-el-kernel-de-linux).
