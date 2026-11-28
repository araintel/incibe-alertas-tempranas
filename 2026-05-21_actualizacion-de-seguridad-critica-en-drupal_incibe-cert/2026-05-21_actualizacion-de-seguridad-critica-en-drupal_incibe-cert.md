---
titulo: "[Actualización 21/05/2026] Actualización de seguridad crítica en Drupal"
slug: "actualizacion-21-05-2026-actualizacion-de-seguridad-critica-en-drupal"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-21 00:00:00"
fecha_publicacion_iso: "2026-05-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "CMS", "Escalada de privilegios", "Integridad", "Vulnerabilidad"]
cve: ["CVE-2026-9082"]
territorio: "Internacional"
identificador: "INCIBE-2026-359"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/actualizacion-de-seguridad-critica-en-drupal"
---


**INCIBE-CERT publicó el 21 de mayo de 2026 el aviso INCIBE-2026-359 de importancia crítica (5 sobre 5).**

## Recursos afectados

No todas las configuraciones se ven afectadas. Cuando se publique el parche se indicará cuáles sí lo están. Sin embargo, en el comunicado, se habla de las siguientes versiones.

Drupal 10 y 11

Las ramas de Drupal con soporte:

11.3.x

11.2.x

10.6.x

10.5.x

Versiones menores del core de Drupal que ya no tienen soporte (Drupal 10 y 11)

Debido a la severidad del problema, se proporcionará una actualización para este fallo, pero únicamente para las versiones 11.1.9 y 10.4.9; por lo que se recomienda a todos los administradores de Drupal que utilicen las versiones 10 u 11, que antes de mañana a la hora de la actualización tengan sus sistemas actualizados a las versiones indicadas:

Sitios con Drupal 11.1 u 11.0, actualizar antes de mañana, como mínimo, a la versión 11.1.9

Sitios con Drupal 10.4, 10.3, 10.2, 10.1 o 10.0, actualizar antes de mañana, como mínimo, a la versión 10.4.9

Estos sitios deben instalar la actualización de seguridad tan pronto como se lance el 20 de mayo y, en un futuro cercano, actualizar sus sistemas a Drupal 11.3 o 10.6.

Versiones del core de Drupal que ya no tienen soporte (Drupal 8 y 9)

Estas versiones están completamente fuera del ciclo de vida, así que no se van a crear actualizaciones para estas ramas. Sin embargo, debido a la severidad de la actualización, se proporcionarán ficheros con el parche para Drupal 8.9 y 9.5.

Estos parches deberán instalarse manualmente y no hay garantías de que funcionen correctamente; asimismo, puede ser que introduzcan otros fallos o regresiones.

Para intentar que el fichero del parche funcione lo mejor posible, se recomienda:

Para sitios con cualquier versión de Drupal 9, estar actualizados a Drupal 9.5.11

Para sitios con cualquier versión de Drupal 8, estar actualizados a Drupal 8.9.20

Para estos productos se recomienda actualizar lo antes posible a versiones con soporte, como mínimo, Drupal 10.6, ya que las versiones 8 y 9 de Drupal ya cuentan con muchísimos fallos y problemas de seguridad sin resolver.

Drupal 7

N…

## Descripción

Drupal ha emitido un comunicado en el que informa de una actualización de seguridad crítica en todos sus sistemas que se hará pública el 20 de mayo de 2026 entre las 19:00 y 23:00 horas (17:00 y 21:00 horas UTC).

## Solución

Para versiones de Drupal sin soporte, en primer lugar, actualizar el sistema a alguna versión válida para la actualización.

El 20 de mayo, cuando se lance la actualización, comprobar si su versión del producto se ve afectada por la vulnerabilidad y, en caso afirmativo, instalar la actualización lo antes posible.

[Actualización 21/05/2026]

Las siguientes versiones estarán disponibles tan pronto como finalice el empaquetado automático. Es posible que reciba un error 404 mientras tanto. Las actualizaciones también podrían estar disponibles antes en Packagist.

Drupal 11:Si utiliza Drupal 11.3.x, actualice a Drupal 11.3.10.

Si utiliza Drupal 11.2.x, actualice a Drupal 11.2.12.

Si utiliza Drupal 11.1.x o 11.0.x, actualice a Drupal 11.1.10.

Drupal 10:Si utiliza Drupal 10.6.x, actualice a Drupal 10.6.9.

Si utiliza Drupal 10.5.x, actualice a Drupal 10.5.10.

Si utiliza Drupal 10.4.x o una versión anterior, actualice a Drupal 10.4.10.

Drupal 9 y 8:Si utiliza alguna versión de Drupal 9, intente aplicar manualmente el parche de Drupal 9.5 para solucionar este problema.

Si utiliza Drupal 8.9, intente aplicar manualmente el parche de Drupal 8.9 para solucionar este problema.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-9082](https://www.cve.org/CVERecord?id=CVE-2026-9082) | Crítica | Si | Drupal |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/actualizacion-de-seguridad-critica-en-drupal).
