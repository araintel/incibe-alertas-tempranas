---
titulo: "Ejecución de código en remoto en ChromaDB"
slug: "ejecucion-de-codigo-en-remoto-en-chromadb"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-20 00:00:00"
fecha_publicacion_iso: "2026-05-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Autenticación", "Inteligencia artificial", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-45829"]
territorio: "Internacional"
identificador: "INCIBE-2026-364"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-de-codigo-en-remoto-en-chromadb"
---


**INCIBE-CERT publicó el 20 de mayo de 2026 el aviso INCIBE-2026-364 de importancia crítica (5 sobre 5).**

## Recursos afectados

ChromaDB desde la versión 10.0.0.

## Descripción

Esteban Tonglet, de HiddenLayer, ha descubierto una vulnerabilidad de severidad crítica que, en caso de ser explotada, permite la ejecución de código en remoto.

## Solución

Actualmente no existe un parche que solucione el problema. Como medidas de mitigación se recomienda:

Priorizar el uso de la ruta de implementación basada en Rust ('chroma run', imágenes de Docker Hub desde 1.0.0) por encima del servidor Python FastAPI. El frontend de Rust no se ve afectado.

Si ejecuta el servidor FastAPI de Python, restringir el acceso de red al puerto ChromaDB solo a clientes de confianza.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-45829](https://www.cve.org/CVERecord?id=CVE-2026-45829) | Crítica | Si | ChromaDB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-de-codigo-en-remoto-en-chromadb).
