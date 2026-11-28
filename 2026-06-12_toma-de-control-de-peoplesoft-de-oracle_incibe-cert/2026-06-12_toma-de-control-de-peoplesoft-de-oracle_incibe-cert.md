---
titulo: "Toma de control de PeopleSoft de Oracle"
slug: "toma-de-control-de-peoplesoft-de-oracle"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-12 00:00:00"
fecha_publicacion_iso: "2026-06-12T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Confidencialidad", "Disponibilidad", "Integridad", "Oracle", "Vulnerabilidad"]
cve: ["CVE-2026-35273"]
territorio: "Internacional"
identificador: "INCIBE-2026-420"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/toma-de-control-de-peoplesoft-de-oracle"
---


**INCIBE-CERT publicó el 12 de junio de 2026 el aviso INCIBE-2026-420 de importancia crítica (5 sobre 5).**

## Recursos afectados

PeopleSoft Enterprise PeopleTools de Oracle, versiones 8.61 y 8.62.

Es posible que haya versiones anteriores afectadas, pero como carecen de mantenimiento no se han analizado.

## Descripción

Bobby Gould, Lucas Miller y Minh Giang de TrendAI Zero Day Initiative y TrendAI Research han descubierto una vulnerabilidad de severidad crítica que, en caso de ser explotada, permite la toma de control del producto por parte de un atacante.

## Solución

El fabricante aporta unas indicaciones de seguridad que se recomienda seguir (es preciso estar registrado) .

En líneas generales se recomienda deshabilitar el servicio Environment Management Hub en configuraciones de múltiples servidores o eliminar la aplicación PSEMHUB directamente en configuraciones de un solo servidor. Si no es posible hacer ninguno de los dos, se recomienda bloquear el acceso externo a /PSEMHUB/* (especialmente /PSEMHUB/hub) y /PSIGW/HttpListeningConnector en el perímetro.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-35273](https://www.cve.org/CVERecord?id=CVE-2026-35273) | Crítica | Si | Oracle |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/toma-de-control-de-peoplesoft-de-oracle).
