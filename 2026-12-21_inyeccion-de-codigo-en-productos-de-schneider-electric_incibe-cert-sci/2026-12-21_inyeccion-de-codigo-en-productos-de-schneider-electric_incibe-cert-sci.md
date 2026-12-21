---
titulo: "Inyección de código en productos de Schneider Electric"
slug: "inyeccion-de-codigo-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-21 00:00:00"
fecha_publicacion_iso: "2026-12-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Control de acceso", "Copia seguridad - backup", "Industria", "Inyección", "Microsoft", "RCE", "Remoto", "SCADA", "Schneider Electric", "Sistemas de control industrial", "Software", "Vulnerabilidad", "Web", "Windows"]
cve: ["CVE-2026-142748"]
territorio: "Internacional"
identificador: "INCIBE-2026-1057"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-de-codigo-en-productos-de-schneider-electric"
---


**INCIBE-CERT publicó el 21 de diciembre de 2026 el aviso INCIBE-2026-1057 de importancia crítica (5 sobre 5).**

## Recursos afectados

Schneider Electric recomienda revisar los sistemas Windows que utilizan IIS y ASP.NET sobre .NET Framework 3.5 o 4.x en los siguientes productos, en todas sus versiones:

EcoStruxure Power Operations, EcoStruxure Power Monitoring Expert y EcoStruxure Site Server.

EcoStruxure Foxboro DCS Maintenance Advisor y EcoStruxure Foxboro DCS Batch Management.

EcoStruxure Geo SCADA Expert.

Plant Integrate iT y LINEoptimize.

Plant iT / brewmaxx: el portal web.

Power Operations, Power Monitoring Expert, Site Server y Geo SCADA Expert requieren revisar el entorno de Microsoft en el que se ejecutan. Estas aplicaciones no están directamente afectadas y no requieren cambios. En Plant iT / brewmaxx, el fallo afecta al entorno del portal web y deja fuera la función SCADA.

## Descripción

Schneider Electric ha publicado información sobre 1 vulnerabilidad de severidad crítica en Microsoft .NET Framework, conocida como NemesIIS. Un atacante remoto sin autenticar con acceso a una aplicación ASP.NET vulnerable podría ejecutar código arbitrario en el servidor que aloja los servicios web de las instalaciones afectadas.

Microsoft ha confirmado la explotación activa de esta vulnerabilidad en servidores IIS con ASP.NET. Schneider Electric continúa investigando su alcance y no ha confirmado ataques contra sus productos.

## Solución

Antes del despliegue, realizar una copia de seguridad y probar los parches en un entorno de desarrollo o aislado. Consultar la actualización de .NET Framework del 8 de diciembre de 2026 y aplicar las medidas que correspondan a cada instalación:

EcoStruxure Foxboro DCS Maintenance Advisor y Batch Management:

Off Mesh: instalar la actualización de Microsoft que corrige [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748).

Mesh: restringir el acceso de red a las aplicaciones basadas en IIS que puedan estar afectadas mientras Schneider Electric valida los parches. Consultar las revisiones del boletín SEVD-2026-352-01 antes de desplegarlos.

Resto de productos:

Power Operations, Power Monitoring Expert y Site Server: instalar la actualización de .NET Framework en los servidores o dispositivos que los alojan.

Geo SCADA Expert: consultar los resultados de las pruebas de compatibilidad e instalar la actualización en los sistemas afectados.

Plant Integrate iT y LINEoptimize: aplicar la actualización de Microsoft en los equipos afectados.

Plant iT / brewmaxx: actualizar el servidor Windows que aloja el portal web.

Tras instalar el parche, reiniciar por completo cada servidor afectado. Reiniciar únicamente IIS o reciclar los grupos de aplicaciones es insuficiente. Comprobar la instalación con Microsoft Defender Vulnerability Management o la herramienta de gestión de actualizaciones de la organización, según la guía de Microsoft.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/inyeccion-de-codigo-en-productos-de-schneider-electric).
