---
titulo: "Escritura fuera de límites en Advanced Batch Management de ABB"
slug: "escritura-fuera-de-limites-en-advanced-batch-management-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-05 00:00:00"
fecha_publicacion_iso: "2026-11-05T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-111497"]
territorio: "Internacional"
identificador: "INCIBE-2026-837"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-advanced-batch-management-de-abb"
---


**INCIBE-CERT publicó el 5 de noviembre de 2026 el aviso INCIBE-2026-837 de importancia crítica (5 sobre 5).**

## Recursos afectados

Advanced Batch Management (ABM), versiones 1.0, 1.1, 1.1b, 1.2 y 1.2.1, cuando incorporen una versión vulnerable de Node.js. La versión instalada puede variar entre proyectos.

## Descripción

ABB ha publicado una vulnerabilidad de severidad crítica en el decodificador Brotli de Node.js utilizado por Advanced Batch Management. Su explotación podría permitir interrumpir el servicio, divulgar memoria del proceso o ejecutar código arbitrario.

En la configuración estándar revisada, ABB no ha identificado una vía predeterminada para alcanzar el decodificador vulnerable; los nodos y flujos personalizados requieren una revisión específica.

## Solución

Actualizar manualmente Node.js siguiendo el boletín de ABB:

ABM 1.2 y 1.2.1 con Node.js 24.x: instalar Node.js 24.22.1 o posterior de esa rama.

ABM 1.0, 1.1 y 1.1b con Node.js 20.x y Node-RED 4: migrar a Node.js 24.22.1 o posterior y comprobar la compatibilidad de nodos y flujos.

Si se utiliza Node-RED 3: actualizar primero a Node-RED 4 o posterior y validar ambos cambios antes de aplicarlos en producción.

Mientras no sea posible actualizar, deshabilitar la descompresión automática de respuestas Brotli en las llamadas HTTP personalizadas o rechazar respuestas con Content-Encoding: br. Si ABM utiliza componentes .NET, instalar también sus correcciones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-advanced-batch-management-de-abb).
