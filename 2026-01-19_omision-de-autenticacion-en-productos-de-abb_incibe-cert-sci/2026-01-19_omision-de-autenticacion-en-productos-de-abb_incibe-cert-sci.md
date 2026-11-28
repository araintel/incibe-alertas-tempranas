---
titulo: "Omisión de autenticación en productos de ABB"
slug: "omision-de-autenticacion-en-productos-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-01-19 00:00:00"
fecha_publicacion_iso: "2026-01-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Explotación de Vulnerabilidades de Configuración", "Vulnerabilidad"]
cve: ["CVE-2025-14510"]
territorio: "Internacional"
identificador: ""
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/omision-de-autenticacion-en-productos-de-abb"
---


**INCIBE-CERT publicó el 19 de enero de 2026 este aviso de importancia crítica (5 sobre 5).**

## Recursos afectados

Los productos afectados son aquellos que tienen integrados el inicio de sesión único de Azure Active Directory y que se han lanzado antes del 20-11-2025. Estos productos son:

ABB Ability OPTIMAX 6.1;

ABB Ability OPTIMAX 6.2;

ABB Ability OPTIMAX 6.3 in version before v6.3.1-251120;

ABB Ability OPTIMAX 6.4 in version before v6.4.1-251120.

## Descripción

ABB ha reportado una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante omitir la autenticación de los sistemas afectados y apagar los mismos, modificar sus configuraciones e instalar y ejecutar código arbitrario.

## Solución

Se recomienda actualizar los productos a todos aquellos clientes que utilicen versiones anteriores de OPTIMAX v6.4 y OPTIMAX v6.3. Las versiones donde la vulnerabilidad está solucionada son:

ABB Ability OPTIMAX versión 6.4.1-251120 o posteriores.

ABB Ability OPTIMAX versión 6.3.1-251120 o posteriores.

Los clientes que continúen usando las versiones OPTIMAX v6.1 o v6.2, que ya no son compatibles, deben comunicarse con ABB para establecer el método apropiado de actuar. A su vez, se recomienda encarecidamente consultar la sección "General security recommendations" para encontrar más información sobre cómo mantener la seguridad de los sistemas afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-14510](https://www.cve.org/CVERecord?id=CVE-2025-14510) | Crítica | No | abb |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/omision-de-autenticacion-en-productos-de-abb).
