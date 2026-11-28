---
titulo: "[Actualización 26/10/2026] Múltiples vulnerabilidades en Java SE y GraalVM de Oracle"
slug: "actualizacion-26-10-2026-multiples-vulnerabilidades-en-java-se-y-graalvm-de-oracle"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Certificado", "Java", "Oracle", "Vulnerabilidad"]
cve: ["CVE-2026-114820", "CVE-2026-91403"]
territorio: "Internacional"
identificador: "INCIBE-2026-768"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-en-java-se-y-graalvm-de-oracle"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-768 de importancia crítica (5 sobre 5).**

## Recursos afectados

Oracle Java SE: 8u511, 8u511-perf, 11.0.33, 17.0.21, 21.0.13, 25.0.5 y 27.0.1.

Oracle GraalVM for JDK: 17.0.21 y 21.0.13.

Oracle GraalVM Enterprise Edition: 21.3.20.

[Actualización 26/10/2026]

Versiones afectadas por [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820):

Oracle Java SE: 8u511-b32, 8u511-perf-b32, 11.0.33.0.2, 17.0.21.0.2, 21.0.13.0.2, 25.0.5.0.2 y 27.0.1.0.2.

Oracle GraalVM for JDK: 17.0.21.0.2 y 21.0.13.0.2.

Oracle GraalVM Enterprise Edition: 21.3.20.0.2.

## Descripción

Oracle ha publicado una alerta de seguridad para una vulnerabilidad de severidad crítica en el componente JSSE de Java SE y GraalVM, que podría ser explotada a través de la red sin autenticación.

[Actualización 26/10/2026]

Oracle ha publicado una nueva alerta sobre [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820), una vulnerabilidad crítica del componente JSSE relacionada con certificados de eMudhra que podría comprometer la confidencialidad e integridad de los datos.

## Solución

Aplicar el parche correspondiente mediante el documento de disponibilidad de parches de Java SE enlazado en la alerta de Oracle y seguir sus instrucciones de instalación.

Oracle recomienda planificar la actualización a una versión con soporte.

[Actualización 26/10/2026]

Aplicar la actualización para [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820) siguiendo el documento de disponibilidad de parches enlazado desde la alerta de Oracle. La actualización elimina los certificados raíz afectados de eMudhra.

Cuando no sea posible instalarla, seguir las mitigaciones oficiales: retirar las raíces indicadas del almacén de confianza, previa copia de seguridad, o configurar la comprobación de revocación según la aplicación. Revisar también los almacenes personalizados y reiniciar los entornos afectados cuando corresponda.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | Oracle |
| [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820) | Crítica | No | Oracle |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-en-java-se-y-graalvm-de-oracle).
