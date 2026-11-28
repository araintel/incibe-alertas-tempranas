---
titulo: "Múltiples vulnerabilidades en GitLab CE/EE de GitLab"
slug: "multiples-vulnerabilidades-en-gitlab-ce-ee-de-gitlab"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-22 00:00:00"
fecha_publicacion_iso: "2026-10-22T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-110264"]
territorio: "Internacional"
identificador: "INCIBE-2026-766"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-ceee-de-gitlab"
---


**INCIBE-CERT publicó el 22 de octubre de 2026 el aviso INCIBE-2026-766 de importancia crítica (5 sobre 5).**

## Recursos afectados

GitLab Community Edition (CE) y Enterprise Edition (EE). Los rangos afectados varían según el CVE; el fallo crítico [CVE-2026-110264](https://www.cve.org/CVERecord?id=CVE-2026-110264) afecta a versiones desde la 7.0 anteriores a las versiones corregidas.

18.11: anteriores a 18.11.13.

19.0: anteriores a 19.0.10.

19.1: anteriores a 19.1.9.

19.2: anteriores a 19.2.9.

19.3: anteriores a 19.3.6.

19.4: anteriores a 19.4.3.

19.5: anteriores a 19.5.1.

La versión mínima afectada difiere para algunas de las vulnerabilidades incluidas en el boletín.

## Descripción

GitLab ha publicado una actualización crítica que corrige vulnerabilidades en CE y EE. La de mayor gravedad, [CVE-2026-110264](https://www.cve.org/CVERecord?id=CVE-2026-110264), consiste en un desbordamiento de entero durante la compilación de expresiones regulares y, en determinadas condiciones, podría permitir a un atacante no autenticado ejecutar código arbitrario en el servidor.

El lanzamiento también corrige vulnerabilidades altas de autenticación y de envenenamiento de caché en los puntos de descubrimiento OAuth/OIDC.

## Solución

Actualizar las instalaciones autogestionadas de GitLab a la última versión corregida disponible para su rama: 19.5.1, 19.4.3, 19.3.6, 19.2.9, 19.1.9, 19.0.10 o 18.11.13.

GitLab.com ya ejecuta una versión corregida. Los clientes de GitLab Dedicated con 19.3.5-internal0, 19.4.2-internal0 o posterior ya incluyen la corrección, según el fabricante.

GitLab ofrece detecciones de amenazas para ayudar a identificar intentos de explotación en instancias autogestionadas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-110264](https://www.cve.org/CVERecord?id=CVE-2026-110264) | Crítica | No | GITLAB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-gitlab-ceee-de-gitlab).
