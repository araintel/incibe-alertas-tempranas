---
titulo: "Múltiples vulnerabilidades en productos de Schneider Electric"
slug: "multiples-vulnerabilidades-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-13 00:00:00"
fecha_publicacion_iso: "2026-10-13T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Autenticidad", "Control de acceso", "HMI", "Schneider Electric", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-102250", "CVE-2026-96434"]
territorio: "Internacional"
identificador: "INCIBE-2026-729"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-13"
---


**INCIBE-CERT publicó el 13 de octubre de 2026 el aviso INCIBE-2026-729 de importancia alta (4 sobre 5).**

## Recursos afectados

Pro-face STW6000, todas las versiones;

Harmony STW6, todas las versiones;

SAGE RTU 1410, versiones anteriores a C3414-500-S02L0;

SAGE RTU 1430, versiones anteriores a C3414-500-S02L0;

SAGE RTU 1450, versiones anteriores a C3414-500-S02L0;

SAGE RTU 2400, versiones anteriores a C3414-500-S02L0;

SAGE RTU 3030 Magnum, versiones anteriores a C3414-500-S02L0;

SAGE RTU 4400, versiones anteriores a C3414-500-S02L0.

## Descripción

Investigadores del programa CyTRICS del Departamento de Energía de Estados Unidos, de Lawrence Livermore National Laboratory y de Sandia National Laboratories han informado sobre una vulnerabilidad, mientras que Schneider Electric ha identificado internamente otra. Las 2 vulnerabilidades son de severidad alta y, en caso de ser explotadas, podrían permitir controlar dispositivos sin autorización, provocar fallos operativos o instalar firmware manipulado para modificar el comportamiento de los equipos.

## Solución

Para los productos SAGE RTU, actualizar el firmware a la versión C3414-500-S02L0. Es necesario reiniciar el dispositivo y comprobar posteriormente la versión instalada desde la página de configuración de la CPU.

Schneider Electric no ha publicado una actualización para Pro-face STW6000 y Harmony STW6. El fabricante recomienda aplicar las siguientes medidas:

utilizar los paneles HMI únicamente en entornos protegidos y sin acceso desde Internet o redes no confiables;

configurar exclusivamente sitios web locales de confianza para la navegación desde el dispositivo;

segmentar la red e instalar un cortafuegos que bloquee los accesos no autorizados;

restringir el uso de dispositivos de almacenamiento portátiles no verificados;

permitir la configuración únicamente a administradores de confianza y usuarios autenticados.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-96434](https://www.cve.org/CVERecord?id=CVE-2026-96434) | Alta | No | SCHNEIDER ELECTRIC |
| [CVE-2026-102250](https://www.cve.org/CVERecord?id=CVE-2026-102250) | Alta | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-schneider-13).
