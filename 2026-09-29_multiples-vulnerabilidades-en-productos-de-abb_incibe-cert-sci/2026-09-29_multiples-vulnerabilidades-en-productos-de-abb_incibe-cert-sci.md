---
titulo: "Múltiples vulnerabilidades en productos de ABB"
slug: "multiples-vulnerabilidades-en-productos-de-abb"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-29 00:00:00"
fecha_publicacion_iso: "2026-09-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Escalada de privilegios", "PLC", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2025-41700", "CVE-2025-41738", "CVE-2026-15952"]
territorio: "Internacional"
identificador: "INCIBE-2026-669"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-abb-8"
---


**INCIBE-CERT publicó el 29 de septiembre de 2026 el aviso INCIBE-2026-669 de importancia alta (4 sobre 5).**

## Recursos afectados

ABB Automation Builder, versiones anteriores a la 2.9.1.

Todos los productos AC500 V3 (PM5xxx) con versiones de firmware anteriores a la 3.9.1.

ABB Protection and Control IED Manager PCM600, versiones 2.14 y anteriores.

## Descripción

Abhinav Agarwal ha informado sobre una de las 3 vulnerabilidades de severidad alta publicadas por ABB que, en caso de ser explotadas, podrían permitir ejecutar código arbitrario, provocar una denegación de servicio (DoS) o elevar privilegios hasta tomar el control del sistema afectado.

## Solución

ABB recomienda aplicar las siguientes actualizaciones:

Actualizar Automation Builder a la versión 2.9.1.

Actualizar el firmware de los productos AC500 V3 a la versión 3.9.1, incluida en Automation Builder 2.9.1.

Actualmente no existe una actualización que corrija la vulnerabilidad de PCM600. Como medida de mitigación, ABB recomienda configurar el servicio ABBPCMSchedulerService para que se ejecute con la misma cuenta de Windows utilizada para ejecutar PCM600:

Abrir la herramienta Services.msc.

Localizar la versión correspondiente de ABBPCMSchedulerService.

Abrir las propiedades del servicio y acceder a la pestaña Log On.

Configurar la misma cuenta de Windows empleada para ejecutar PCM600.

Comprobar que la cuenta dispone del permiso Log on as a service.

Cuando esté habilitada la autenticación del IED, la herramienta Scheduler de PCM600 también deberá utilizar esa misma cuenta de Windows.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2025-41700](https://www.cve.org/CVERecord?id=CVE-2025-41700) | Alta | No | ABB |
| [CVE-2025-41738](https://www.cve.org/CVERecord?id=CVE-2025-41738) | Alta | No | ABB |
| [CVE-2026-15952](https://www.cve.org/CVERecord?id=CVE-2026-15952) | Alta | No | ABB |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-abb-8).
