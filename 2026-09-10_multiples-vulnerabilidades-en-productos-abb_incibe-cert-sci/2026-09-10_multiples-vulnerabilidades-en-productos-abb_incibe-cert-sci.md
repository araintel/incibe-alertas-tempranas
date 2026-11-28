---
titulo: "Múltiples vulnerabilidades en productos ABB"
slug: "multiples-vulnerabilidades-en-productos-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-10 00:00:00"
fecha_publicacion_iso: "2026-09-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Denegación de servicio - DoS - DDoS", "Escalada de privilegios", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-81572", "CVE-2026-81573", "CVE-2026-81574", "CVE-2026-81575", "CVE-2026-81576"]
territorio: "Internacional"
identificador: "INCIBE-2026-618"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-abb-ability-zenon"
---


**INCIBE-CERT publicó el 10 de septiembre de 2026 el aviso INCIBE-2026-618 de importancia alta (4 sobre 5).**

## Recursos afectados

ABB zenon: versión 14 y anteriores;

AC 800PEC: todas las versiones anteriores a la 5.4.5.2;

AC 800PEC ARM: todas las versiones;

AC 800PEC Tool: todas las versiones;

AC 800PEC Tool Cheetah: todas las versiones;

Control Terminal (xCT): todas las versiones.

Las vulnerabilidades afectan a estos productos en aquellas instalaciones que incluyan el componente WIBU-Systems CodeMeter Runtime para Windows, utilizado para la concesión de licencias de software y la gestión de las mismas. Se ven afectadas las versiones de CodeMeter Runtime anteriores a la 8.41a. Los sistemas que no incluyen ni utilizan este componente CodeMeter Runtime no se ven afectados.

## Descripción

ABB ha publicado 5 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante escalar privilegios, leer y sobrescribir datos sensibles de configuración o provocar una denegación de servicio.

## Solución

Actualizar WIBU-Systems CodeMeter Runtime a la versión 8.41a o posterior;

AC 800PEC: actualizar a la version 5.4.5.2;

AC 800PEC ARM: actualizar a la version 3.0.0.0 (Prevista para el primer trimestre de 2027);

AC 800PEC Tool: no está previsto, en la fase clásica del ciclo de vida;

AC 800PEC Tool Cheetah: actualizar a la versión 3.0.0.0 (Prevista para el primer trimestre de 2027);

Control Terminal (xCT): no está previsto, en la fase clásica del ciclo de vida;

Cuando la actualización no sea viable, ABB recomienda a los propietarios de los activos que realicen una evaluación de riesgos y apliquen controles compensatorios, como el aislamiento de la red, las restricciones de acceso y una mayor supervisión de los sistemas afectados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-81572](https://www.cve.org/CVERecord?id=CVE-2026-81572) | Alta | No | ABB |
| [CVE-2026-81573](https://www.cve.org/CVERecord?id=CVE-2026-81573) | Alta | No | ABB |
| [CVE-2026-81574](https://www.cve.org/CVERecord?id=CVE-2026-81574) | Alta | No | ABB |
| [CVE-2026-81575](https://www.cve.org/CVERecord?id=CVE-2026-81575) | Alta | No | ABB |
| [CVE-2026-81576](https://www.cve.org/CVERecord?id=CVE-2026-81576) | Alta | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-abb-ability-zenon).
