---
titulo: "Múltiples vulnerabilidades en DCMTK de OFFIS"
slug: "multiples-vulnerabilidades-en-dcmtk-de-offis"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Borrado de datos", "Control de acceso", "Disponibilidad", "Integridad", "Sector sanitario - salud", "Sistemas de control industrial", "Vulnerabilidad"]
cve: []
territorio: "Internacional"
identificador: "INCIBE-2026-971"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-dcmtk-de-offis"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-971 de importancia crítica (5 sobre 5).**

## Recursos afectados

OFFIS DCMTK (DICOM Toolkit) desde 3.5.4 hasta 3.7.0, ambas versiones incluidas.

## Descripción

Abhinav Agarwal ha informado sobre 2 vulnerabilidades en DCMTK de OFFIS, 1 de severidad crítica y 1 media. Un atacante sin autenticar podría borrar o sustituir objetos DICOM en un área de almacenamiento de solo lectura. El segundo fallo podría hacer que la limpieza automática por cuota eliminase registros de estudios distintos del que correspondía borrar.

## Solución

OFFIS ha incorporado las correcciones al repositorio de DCMTK. Si se compila el producto, integrar los cambios corregidos y comprobar el comportamiento del almacenamiento antes del despliegue. Si DCMTK forma parte de una aplicación sanitaria de terceros, solicitar al proveedor una compilación que incluya las correcciones. El boletín de CISA no identifica una versión estable corregida.

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-dcmtk-de-offis).
