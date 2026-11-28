---
titulo: "[Actualización 26/10/2026] Impacto de vulnerabilidades críticas de PHP en productos de QNAP"
slug: "actualizacion-26-10-2026-impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-qnap"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-26 00:00:00"
fecha_publicacion_iso: "2026-10-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "PHP", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-109618", "CVE-2026-109619"]
territorio: "Internacional"
identificador: "INCIBE-2026-778"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-qnap"
---


**INCIBE-CERT publicó el 26 de octubre de 2026 el aviso INCIBE-2026-778 de importancia crítica (5 sobre 5).**

## Recursos afectados

QTS 6.1.0; QTS 5.2.11 y anteriores.

QuTS hero h6.1.0; h6.0.x; h5.2.11 y anteriores.

QuTScloud c5.2.9 y anteriores.

QuMagie 2.10.1 y anteriores.

Note Station 3 3.9.14 y anteriores.

QNE (ADRA) 1.0.7 y anteriores.

QVR Surveillance 3.0.3 y anteriores, únicamente en modelos ARM32.

TVR OS 1.0.4 y anteriores.

[Actualización 26/10/2026]

Para QTS, QuTS hero y QuTScloud, la afectación comprende las compilaciones anteriores a las versiones corregidas indicadas en Solución. Los números de rama del listado original deben interpretarse junto con esas compilaciones.

## Descripción

QNAP ha publicado un aviso sobre dos vulnerabilidades críticas de PHP que afectan a varios de sus productos y podrían permitir a un atacante remoto no autenticado ejecutar código arbitrario.

[Actualización 26/10/2026]

QNAP ha publicado correcciones para QTS, QuTS hero y QuTScloud. Continúa preparando actualizaciones para otros productos afectados.

## Solución

[Actualización 26/10/2026]

Actualizar a la versión correspondiente a la rama instalada o a una posterior:

QTS 6.1.0.3656 build 20261023.

QTS 5.2.11.3661 build 20261023.

QuTS hero h6.1.0.3656 build 20261023.

QuTS hero h6.0.2.3656 build 20261023.

QuTS hero h5.2.11.3661 build 20261023.

QuTScloud c5.2.9.3661 build 20261023.

Las correcciones de Note Station 3, QNE (ADRA), QVR Surveillance para ARM32 y TVR OS siguen pendientes. QuMagie continúa entre los productos afectados, sin versión corregida especificada.

Consultar el boletín QSA-26-18 y mantener las mitigaciones hasta aplicar las correcciones.

Las actualizaciones de QNAP no cubren el PHP de contenedores de Container Station ni de aplicaciones de terceros; solicitar sus correcciones al proveedor correspondiente.

Mientras tanto:

Retirar la exposición directa a Internet y desactivar las redirecciones de puertos y UPnP.

Utilizar una VPN y restringir la administración a redes de confianza.

Detener las aplicaciones afectadas y los servicios que no sean necesarios.

Revisar QuLog Center y ejecutar Security Center y Malware Remover actualizados.

Desactivar Web Server no protege la interfaz de administración. Estas medidas reducen la exposición, pero no corrigen las vulnerabilidades.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) | Crítica | No definido | QNAP |
| [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619) | Crítica | No definido | QNAP |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/impacto-de-vulnerabilidades-criticas-de-php-en-productos-de-qnap).
