---
titulo: "Credenciales predeterminadas en SuprOS de Hitachi Energy"
slug: "credenciales-predeterminadas-en-supros-de-hitachi-energy"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-02-13 00:00:00"
fecha_publicacion_iso: "2026-02-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["0day", "Autenticación", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-7740"]
territorio: "Internacional"
identificador: ""
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/credenciales-predeterminadas-en-supros-de-hitachi-energy"
---


**INCIBE-CERT publicó el 13 de febrero de 2026 este aviso de importancia alta (4 sobre 5).**

## Recursos afectados

SuprOS en la versión 9.2.1 y anteriores;

SuprOS en la versión 9.2.2.0.

## Descripción

Hitachi Energy ha reportado 1 vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante local autenticado acceder a través de una cuenta de administrador creada durante la implementación del producto.

## Solución

Se recomienda consultar el documento Directrices de Implementación Segura, tal y como se describe en el capítulo 4.3.

Para las versiones de SuprOS 9.2.1 y anteriores, se recomienda eliminar las cuentas no deseadas y/o cambiar las contraseñas predeterminadas.

Para la versión de SuprOS 9.2.2.0, se recomienda cambiar la contraseña de root. Si se actualiza desde una versión anterior, es recomendable eliminar las cuentas no deseadas y/o cambiar las contraseñas predeterminadas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-7740](https://www.cve.org/CVERecord?id=CVE-2025-7740) | Alta | No | Hitachi Energy |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/credenciales-predeterminadas-en-supros-de-hitachi-energy).
