---
titulo: "Uso de memoria tras su liberación en OPTIMAX de ABB"
slug: "uso-de-memoria-tras-su-liberacion-en-optimax-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-12 00:00:00"
fecha_publicacion_iso: "2026-11-12T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-858"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-tras-su-liberacion-en-optimax-de-abb"
---


**INCIBE-CERT publicó el 12 de noviembre de 2026 el aviso INCIBE-2026-858 de importancia crítica (5 sobre 5).**

## Recursos afectados

ABB Ability OPTIMAX, ramas 6.4.x y 6.5.x, sin el parche del sistema operativo correspondiente.

## Descripción

ABB ha publicado 1 vulnerabilidad de severidad crítica en el subsistema IPv4 del núcleo Linux de ABB Ability OPTIMAX. Un atacante con acceso de red al producto podría ejecutar código arbitrario o interrumpir el servicio sin autenticación.

## Solución

Aplicar el parche del sistema operativo correspondiente a la rama instalada.

6.4.x — don_osupdate_v6.4.1-261107.

6.5.x — don_osupdate_v6.5.1-261106.

Si debe aplazarse el parche, ABB propone filtrar temporalmente los paquetes TCP entrantes sobre IPv4 que contengan opciones IP. Probar la regla en un entorno de preproducción y volver a aplicarla tras cada reinicio hasta instalar la corrección. Consultar el procedimiento de filtrado citado por ABB.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/uso-de-memoria-tras-su-liberacion-en-optimax-de-abb).
