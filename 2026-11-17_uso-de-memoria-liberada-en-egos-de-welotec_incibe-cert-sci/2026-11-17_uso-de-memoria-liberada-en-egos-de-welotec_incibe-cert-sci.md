---
titulo: "Uso de memoria liberada en egOS de Welotec"
slug: "uso-de-memoria-liberada-en-egos-de-welotec"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-17 00:00:00"
fecha_publicacion_iso: "2026-11-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Disponibilidad", "Linux", "RCE", "Remoto", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-900"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-egos-de-welotec"
---


**INCIBE-CERT publicó el 17 de noviembre de 2026 el aviso INCIBE-2026-900 de importancia crítica (5 sobre 5).**

## Recursos afectados

Equipos Welotec con egOS anterior a 1.11.2.

EG400 Mk2: EG400Mk2-D11001-000101, EG400Mk2-D11101-000101.

EG500: EG503W, EG503L, EG503W_4GB, EG503L_4GB, EG503L-G.

EG500 Mk2: EG500Mk2-A11101-000101, EG500Mk2-A11001-000101, EG500Mk2-B11101-000101, EG500Mk2-B11001-000101, EG500Mk2-C11101-000101, EG500Mk2-C11001-000101, EG500Mk2-A12011-000101, EG500Mk2-A11001-000201, EG500Mk2-A21101-000101.

EG600: EG602W, EG602L.

EG600 Mk2: EG603W Mk2, EG603L Mk2.

EG800: EG802W, EG804W, EG802W_i7_512GB_DinRail, EG802W_i7_512GB_w/o DinRail, EG804W Pro.

## Descripción

Xinyang Ge, de Anthropic, en coordinación con CERT@VDE ha informado sobre 1 vulnerabilidad de severidad crítica en el núcleo Linux que incorpora egOS de Welotec. En caso de ser explotada podría provocar la caída del equipo, leer o corromper memoria o, en determinadas condiciones, ejecutar código con privilegios del núcleo.

## Solución

Actualizar egOS a 1.11.2 o posterior en todos los modelos afectados. Mientras se aplica la actualización, restringir el acceso TCP a sistemas de confianza y desactivar los servicios TCP que no se utilicen.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | WELOTEC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-liberada-en-egos-de-welotec).
