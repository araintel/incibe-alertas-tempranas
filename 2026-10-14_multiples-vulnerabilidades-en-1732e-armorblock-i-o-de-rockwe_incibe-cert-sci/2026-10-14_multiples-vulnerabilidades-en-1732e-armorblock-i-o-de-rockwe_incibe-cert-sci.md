---
titulo: "Múltiples vulnerabilidades en 1732E ArmorBlock I/O de Rockwell Automation"
slug: "multiples-vulnerabilidades-en-1732e-armorblock-i-o-de-rockwell-automation"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticación", "Denegación de servicio - DoS - DDoS", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-12655", "CVE-2026-12656"]
territorio: "Internacional"
identificador: "INCIBE-2026-734"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-1732e-armorblock-io-de-rockwell-automation"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-734 de importancia alta (4 sobre 5).**

## Recursos afectados

1732E ArmorBlock I/O, versión 3.012 y anteriores:

Afectados por [CVE-2026-12655](https://www.cve.org/CVERecord?id=CVE-2026-12655) y [CVE-2026-12656](https://www.cve.org/CVERecord?id=CVE-2026-12656): 1732E-IB16M12R, 1732E-OB16M12R, 1732E-16CFGM12R, 1732E-IB16M12DR, 1732E-OB16M12DR y 1732E-8X8M12DR.

Afectados únicamente por [CVE-2026-12655](https://www.cve.org/CVERecord?id=CVE-2026-12655): 1732E-16CFGM12QCWR, 1732E-12X4M12QCDR, 1732E-16CFGM12QCR, 1732E-16CFGM12P5QCR, 1732E-12X4M12P5QCDR y 1732E-16CFGM12P5QCWR.

## Descripción

Rockwell Automation ha publicado 2 vulnerabilidades de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante no autenticado modificar la contraseña del servidor web, tomar el control de la cuenta de administrador, cambiar la configuración del dispositivo o provocar una denegación de servicio (DoS).

## Solución

Actualizar el firmware de los dispositivos afectados a la versión 3.013.

Cuando no sea posible actualizar inmediatamente, aplicar las buenas prácticas de seguridad de Rockwell Automation. El fabricante no ha proporcionado soluciones alternativas específicas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-12655](https://www.cve.org/CVERecord?id=CVE-2026-12655) | Alta | No | ROCKWELL AUTOMATION |
| [CVE-2026-12656](https://www.cve.org/CVERecord?id=CVE-2026-12656) | Alta | No | ROCKWELL AUTOMATION |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-1732e-armorblock-io-de-rockwell-automation).
