---
titulo: "Múltiples vulnerabilidades en SkyView HDX EFIS de Dynon"
slug: "multiples-vulnerabilidades-en-skyview-hdx-efis-de-dynon"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-11 00:00:00"
fecha_publicacion_iso: "2026-12-11T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Aéreo", "Autenticación", "Código arbitrario", "Confidencialidad", "Control de acceso", "Disponibilidad", "Dispositivo", "Integridad", "Intercambio de archivos", "Redes", "Sector transporte", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad"]
cve: ["CVE-2026-126927", "CVE-2026-126928", "CVE-2026-126929", "CVE-2026-126930"]
territorio: "Internacional"
identificador: "INCIBE-2026-1013"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-skyview-hdx-efis-de-dynon"
---


**INCIBE-CERT publicó el 11 de diciembre de 2026 el aviso INCIBE-2026-1013 de importancia crítica (5 sobre 5).**

## Recursos afectados

SkyView HDX SV-HDX1100, versión 16.7.2.12073 y anteriores.

SkyView HDX SV-HDX800, versión 16.7.2.12073 y anteriores.

## Descripción

Dolev Aviv, de CYVIATION, ha informado a CISA sobre 4 vulnerabilidades de severidad alta en el sistema electrónico de instrumentos de vuelo SkyView HDX de Dynon. Un atacante con acceso local o a la red adyacente podría ejecutar comandos con privilegios elevados, reiniciar la unidad o alterar los datos de vuelo que ve el piloto. El control previo de la pantalla también le permitiría enviar órdenes al piloto automático sin intervención del piloto, con el consiguiente riesgo para la seguridad del vuelo.

## Solución

Se recomienda contactar con el fabricante a través de support@dynon.com para recibir indicaciones sobre los equipos afectados.

Antes de introducir cambios, evaluar su impacto en la seguridad y la operación de la aeronave con el personal autorizado. Limitar el acceso a los equipos y mantener las interfaces de red aisladas de Internet y de redes que no sean de confianza.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-126927](https://www.cve.org/CVERecord?id=CVE-2026-126927) | Alta | No | DYNON |
| [CVE-2026-126928](https://www.cve.org/CVERecord?id=CVE-2026-126928) | Alta | No | DYNON |
| [CVE-2026-126929](https://www.cve.org/CVERecord?id=CVE-2026-126929) | Alta | No | DYNON |
| [CVE-2026-126930](https://www.cve.org/CVERecord?id=CVE-2026-126930) | Alta | No | DYNON |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-skyview-hdx-efis-de-dynon).
