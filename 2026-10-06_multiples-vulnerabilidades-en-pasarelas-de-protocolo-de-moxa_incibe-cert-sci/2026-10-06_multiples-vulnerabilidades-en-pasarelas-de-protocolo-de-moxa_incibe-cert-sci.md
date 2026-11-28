---
titulo: "Múltiples vulnerabilidades en pasarelas de protocolo de Moxa"
slug: "multiples-vulnerabilidades-en-pasarelas-de-protocolo-de-moxa"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-06 00:00:00"
fecha_publicacion_iso: "2026-10-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Protocolo industrial", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-86325", "CVE-2026-86326"]
territorio: "Internacional"
identificador: "INCIBE-2026-698"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-pasarelas-de-protocolo-de-moxa"
---


**INCIBE-CERT publicó el 6 de octubre de 2026 el aviso INCIBE-2026-698 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones de firmware están afectadas por [CVE-2026-86325](https://www.cve.org/CVERecord?id=CVE-2026-86325):

MGate MB3170 y MB3270, versiones 4.7 y anteriores;

MGate MB3180, versiones 2.7 y anteriores;

MGate MB3280, versiones 4.6 y anteriores;

MGate MB3480, versiones 4.5 y anteriores;

MGate MB3660, versiones 3.4 y anteriores;

MGate 5217, versiones 1.5 y anteriores.

[CVE-2026-86326](https://www.cve.org/CVERecord?id=CVE-2026-86326) afecta a todas las versiones de firmware de:

MGate MB3170/MB3270;

MGate MB3180/MB3280/MB3480;

MGate MB3660;

MGate EIP3170/EIP3270;

MGate 5101-PBM-MN, 5102-PBM-PN, 5103, 5105-MB-EIP, 5109, 5111, 5114, 5118 y 5119;

MGate 5216 y 5217;

MGate W5108/W5208, productos fuera de producción.

## Descripción

Moxa ha publicado 2 vulnerabilidades: una de severidad crítica y otra de severidad alta que, en caso de ser explotadas, podrían permitir acceder a credenciales almacenadas en la memoria, modificar el contenido de la memoria, provocar una denegación de servicio (DoS), ejecutar código no autorizado o instalar firmware manipulado de forma persistente.

## Solución

Actualizar los productos afectados por [CVE-2026-86325](https://www.cve.org/CVERecord?id=CVE-2026-86325) a las siguientes versiones:

MGate MB3170 y MB3270: 4.7.1;

MGate MB3180: 2.7.1;

MGate MB3280: 4.6.3;

MGate MB3480: 4.5.1;

MGate MB3660: 3.4.5;

MGate 5217: 1.5.5.

Los parches deben solicitarse al soporte técnico de Moxa.

Para [CVE-2026-86326](https://www.cve.org/CVERecord?id=CVE-2026-86326) no se ha publicado una actualización. Moxa recomienda obtener el firmware únicamente desde fuentes oficiales y aplicar las medidas recogidas en las guías de bastionado de las series MGate MB3000 y MGate 5000.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-86325](https://www.cve.org/CVERecord?id=CVE-2026-86325) | Crítica | No | MOXA |
| [CVE-2026-86326](https://www.cve.org/CVERecord?id=CVE-2026-86326) | Alta | No | MOXA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-pasarelas-de-protocolo-de-moxa).
