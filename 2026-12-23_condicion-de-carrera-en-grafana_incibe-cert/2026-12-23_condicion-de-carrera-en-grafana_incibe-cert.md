---
titulo: "Condición de carrera en Grafana"
slug: "condicion-de-carrera-en-grafana"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-23 00:00:00"
fecha_publicacion_iso: "2026-12-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Configuración", "Datos", "Denegación de servicio - DoS - DDoS", "Disponibilidad", "Permisos", "RCE", "Remoto", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-142621"]
territorio: "Internacional"
identificador: "INCIBE-2026-1066"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/condicion-de-carrera-en-grafana"
---


**INCIBE-CERT publicó el 23 de diciembre de 2026 el aviso INCIBE-2026-1066 de importancia crítica (5 sobre 5).**

## Recursos afectados

Grafana OSS y Grafana Enterprise con la función sqlExpressions habilitada:

Ramas 12.1, 12.2 y 12.3: el registro CVE identifica las versiones 12.1.10, 12.2.8 y 12.3.6, respectivamente.

Ramas 12.4 y 13.0: revisar las instalaciones sin la corrección, en particular las versiones 12.4.2 y 13.0.0 citadas en el registro CVE.

Ramas 13.1 a 13.4: revisar las versiones anteriores a las correcciones indicadas en el apartado de solución. Desde la versión 13.1.0, las expresiones SQL están habilitadas por defecto.

## Descripción

OpenAI ha informado sobre 1 vulnerabilidad de severidad crítica en las expresiones SQL de Grafana. Un usuario con el rol Viewer podría provocar la caída del servidor o ejecutar código con los permisos del proceso de Grafana. Un visitante sin autenticar también podría aprovechar el fallo si el acceso anónimo tiene asignado ese rol.

## Solución

Si no se puede actualizar de inmediato, deshabilitar la función sqlExpressions en la configuración de Grafana y comprobar que el cambio se aplica a todas las instancias. Grafana confirma que esta medida evita la explotación.

Instalar desde el portal de descargas de Grafana la versión corregida correspondiente:

Grafana 12.4.x: 12.4.18 o posterior de la misma rama.

Grafana 13.0.x: 13.0.16 o posterior de la misma rama.

Grafana 13.1.x: 13.1.13 o posterior de la misma rama.

Grafana 13.2.x: 13.2.9 o posterior de la misma rama.

Grafana 13.3.x: 13.3.4 o posterior de la misma rama.

Grafana 13.4.x: 13.4.1 o posterior de la misma rama.

En instalaciones 12.1, 12.2 o 12.3, mantener desactivadas las expresiones SQL hasta migrar a una rama compatible con la corrección.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142621](https://www.cve.org/CVERecord?id=CVE-2026-142621) | Crítica | No | GRAFANA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/condicion-de-carrera-en-grafana).
