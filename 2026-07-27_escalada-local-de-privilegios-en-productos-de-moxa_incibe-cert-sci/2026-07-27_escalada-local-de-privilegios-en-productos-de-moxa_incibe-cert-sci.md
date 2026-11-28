---
titulo: "Escalada local de privilegios en productos de Moxa"
slug: "escalada-local-de-privilegios-en-productos-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-27 00:00:00"
fecha_publicacion_iso: "2026-07-27T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Aviso", "Escalada de privilegios", "IIoT", "Industria", "Linux", "Vulnerabilidad"]
cve: ["CVE-2026-46333"]
territorio: "Internacional"
identificador: "INCIBE-2026-509"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escalada-local-de-privilegios-en-productos-de-moxa"
---


**INCIBE-CERT publicó el 27 de julio de 2026 el aviso INCIBE-2026-509 de importancia alta (4 sobre 5).**

## Recursos afectados

Se ven afectados diversos productos de Moxa que ejecutan Moxa Industrial Linux (MIL) o distribuciones Debian suministradas por el fabricante, entre ellos:

Series UC;

Series V;

Series VM;

Series ioThinx 4530;

Series AIG;

Series BXP;

Series DRP;

Series RKP.

Para comprobar las versiones de firmware afectadas, se recomienda revisar el aviso enlazado en las referencias.

## Descripción

Moxa ha publicado un aviso de seguridad para informar sobre una vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante con acceso a una cuenta de usuario local obtenga privilegios de administrador, acceda a información sensible y ejecute comandos con privilegios elevados.

## Solución

Moxa recomienda aplicar las actualizaciones indicadas en el aviso de seguridad para los productos basados en MIL3, MIL4 y en las plataformas Debian afectadas.

Para los dispositivos que ejecutan MIL1, las actualizaciones de firmware todavía no están disponibles. Como medida temporal, el fabricante recomienda eliminar los permisos SUID del binario ssh-keysign y los permisos SGID de chage, además de hacer persistentes estos cambios mediante dpkg-statoverride, hasta que se publiquen las correspondientes actualizaciones de firmware.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-46333](https://www.cve.org/CVERecord?id=CVE-2026-46333) | Alta | No | Moxa |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escalada-local-de-privilegios-en-productos-de-moxa).
