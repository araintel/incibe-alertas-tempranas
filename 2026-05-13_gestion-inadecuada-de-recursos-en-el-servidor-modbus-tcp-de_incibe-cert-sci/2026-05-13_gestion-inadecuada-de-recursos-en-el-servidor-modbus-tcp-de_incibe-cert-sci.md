---
titulo: "Gestión inadecuada de recursos en el servidor Modbus TCP de CODESYS"
slug: "gestion-inadecuada-de-recursos-en-el-servidor-modbus-tcp-de-codesys"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-13 00:00:00"
fecha_publicacion_iso: "2026-05-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Industria", "PLC", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-35227"]
territorio: "Internacional"
identificador: ""
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/gestion-inadecuada-de-recursos-en-el-servidor-modbus-tcp-de-codesys"
---


**INCIBE-CERT publicó el 13 de mayo de 2026 este aviso de importancia alta (4 sobre 5).**

## Recursos afectados

Versiones de CODESYS Modbus anteriores a la 4.6.0.0. Solo los proyectos de CODESYS que incluyen una configuración de servidor Modbus TCP.

## Descripción

CODESYS ha informado sobre una vulnerabilidad reportada por ABB Schweiz AG. Esta vulnerabilidad, de criticidad alta, podría permitir que un atacante remoto no autenticado agote todas las conexiones TCP disponibles en la pila del servidor CODESYS Modbus TCP si logra explotar con éxito una condición de carrera en el manejo de conexiones, impidiendo que los clientes legítimos establezcan nuevas conexiones.

## Solución

El fabricante recomienda actualizar a la versión 4.6.0.0, que corrige la vulnerabilidad.

Para aplicar la corrección en proyectos existentes de CODESYS:

Actualizar el servidor Modbus TCP en el árbol de dispositivos a la última versión;

Descargar la aplicación CODESYS al PLC después de la actualización.

El sistema de desarrollo CODESYS y los complementos se pueden descargar e instalar desde el instalador CODESYS o desde la tienda de CODESYS.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-35227](https://www.cve.org/CVERecord?id=CVE-2026-35227) | Alta | No | CODESYS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/gestion-inadecuada-de-recursos-en-el-servidor-modbus-tcp-de-codesys).
