---
titulo: "Inyección SQL en CabinPaq de Don Hierro"
slug: "inyeccion-sql-en-cabinpaq-de-don-hierro"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-24 00:00:00"
fecha_publicacion_iso: "2026-11-24T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Control de acceso", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2026-125735"]
territorio: "Internacional"
identificador: "INCIBE-2026-945"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-cabinpaq-de-don-hierro"
---


**INCIBE-CERT publicó el 24 de noviembre de 2026 el aviso INCIBE-2026-945 de importancia alta (4 sobre 5).**

## Recursos afectados

CabinPaq de Don Hierro, versiones v.1.2.94 y v.1.2.136. El fallo afecta al módulo de introducción manual de códigos del terminal.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad alta que afecta a CabinPaq de Don...

## Solución

El fabricante ha sustituido la construcción dinámica insegura de consultas por consultas parametrizadas y ha reforzado la validación de las entradas de PIN y QR. Tras el despliegue, ha validado la corrección mediante pruebas funcionales y de seguridad dentro del alcance comunicado.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-125735](https://www.cve.org/CVERecord?id=CVE-2026-125735) | Alta | No | Don Hierro |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-sql-en-cabinpaq-de-don-hierro).
