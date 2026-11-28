---
titulo: "Múltiples vulnerabilidades en productos de Check Point"
slug: "multiples-vulnerabilidades-en-productos-de-check-point"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-13 00:00:00"
fecha_publicacion_iso: "2026-11-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619", "CVE-2026-123039"]
territorio: "Internacional"
identificador: "INCIBE-2026-864"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-check-point-0"
---


**INCIBE-CERT publicó el 13 de noviembre de 2026 el aviso INCIBE-2026-864 de importancia crítica (5 sobre 5).**

## Recursos afectados

PHP2Shell. Check Point Security Gateways, incluidos Force Firewalls y Cloud Firewalls, de R80 a R82.20 con interfaces web vulnerables. También afecta a Spark Firewalls de las ramas R77.20.x, R80.20.x, R81.10.x y R82.00.x. La exposición depende de los servicios habilitados y de las correcciones instaladas.

Gaia, servicio DynamicCLI. Security Gateways, servidores de gestión, servidores multidominio y servidores de registro con Gaia R81.20, R82, R82.10 o R82.20 sin la corrección. El aviso técnico del fabricante también señala versiones anteriores desde R80.30.

Gaia Portal. Security Gateways, servidores de gestión, servidores multidominio y servidores de registro con Gaia R81.20, R82 o R82.10 sin la corrección.

Scalable Platforms. ElasticXL, Maestro y Chassis con R81.20 o R82 sin la corrección.

## Descripción

Check Point ha publicado un boletín sobre 5 vulnerabilidades, 2 de severidad crítica, 2 altas y 1 baja, en sus productos de seguridad.

Check Point Research observó ataques entre el 30 de octubre y el 4 de noviembre contra Security Gateways sin parche con el portal Mobile Access expuesto a Internet. Los atacantes explotaron PHP2Shell para obtener acceso inicial y un fallo de DynamicCLI para conseguir privilegios de root y mantener el acceso.

## Solución

Instalar cuanto antes el Jumbo Hotfix Accumulator de noviembre en los servidores de gestión y Security Gateways afectados. Priorizar los equipos con el portal Mobile Access expuesto a Internet.

R82.20 Take 14.

R82.10 Take 52.

R82 Take 132.

R81.20 Take 174.

Para Spark Firewalls, instalar la versión que incorpore la corrección de PHP2Shell para el modelo. Consultar el boletín sk1000302 y el listado de versiones de Spark Firewalls.

Si se debe aplazar la actualización de Gaia y se puede prescindir de DynamicCLI, Check Point indica detener dynamic_server e impedir su reinicio según el procedimiento de mitigación de sk1000362.

Revisar los indicadores de compromiso de Check Point Research e investigar cualquier coincidencia.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | Sí | CHECK POINT |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | Sí | CHECK POINT |
| [CVE-2026-123039](https://www.cve.org/CVERecord?id=CVE-2026-123039) | Alta | Sí | CHECK POINT |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-check-point-0).
