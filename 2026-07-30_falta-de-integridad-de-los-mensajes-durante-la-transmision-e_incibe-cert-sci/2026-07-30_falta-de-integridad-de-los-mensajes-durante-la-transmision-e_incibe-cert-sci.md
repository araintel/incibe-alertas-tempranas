---
titulo: "Falta de integridad de los mensajes durante la transmisión en productos de Mitsubishi Electric"
slug: "falta-de-integridad-de-los-mensajes-durante-la-transmision-en-productos-de-mitsubishi-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-07-30 00:00:00"
fecha_publicacion_iso: "2026-07-30T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["0day", "Aviso", "Denegación de servicio - DoS - DDoS", "Infraestructura crítica", "Protocolo industrial", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-13584"]
territorio: "Internacional"
identificador: "INCIBE-2026-520"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/falta-de-integridad-de-los-mensajes-durante-la-transmision-en-productos-de"
---


**INCIBE-CERT publicó el 30 de julio de 2026 el aviso INCIBE-2026-520 de importancia alta (4 sobre 5).**

## Recursos afectados

Los siguientes productos Mitsubishi Electric que utilizan el protocolo CC-Link IE TSN, en todas sus versiones, se encuentran afectados, entre otros:

MELSEC MX Controller (series MX-R y MX-F);

Módulos Master/Local RJ71GN11-T2/SX/EIP;

FX5-CCLGN-MS;

Tarjetas de interfaz CC-Link IE TSN NZ81GN11-SX/T2;

Módulos de movimiento RD78G y FX5-40SSC-G / FX5-80SSC-G;

Módulos remotos NZ2GN y módulos analógicos/digitales asociados;

Servos MELSERVO-J5 y MELSERVO-JET;

Variadores FR-A800/F800/E800;

Robots industriales CR800-D;

Equipos MELIPC;

Terminales GOT3000;

Software de control y desarrollo MELSOFT y SDK relacionados con CC-Link IE TSN.

## Descripción

Mitsubishi Electric ha publicado información sobre 1 vulnerabilidad de severidad alta que, en caso de ser explotada, podría permitir a un atacante alterar los valores de control transmitidos, provocando un funcionamiento incorrecto de los equipos o interfiriendo en sus funciones de control, lo que puede derivar en una denegación de servicio (DoS).

## Solución

Mitsubishi Electric no ha publicado una actualización de software para corregir esta vulnerabilidad y recomienda aplicar las siguientes medidas de mitigación:

restringir el acceso físico a los dispositivos afectados y a la red CC-Link IE TSN, mediante controles como el cierre de armarios de control, la protección de los puertos Ethernet y el control de acceso a las instalaciones;

operar los equipos únicamente dentro de redes de confianza, aisladas de redes no confiables mediante firewalls u otras medidas de segmentación;

configurar adecuadamente las credenciales y los privilegios de acceso de los dispositivos de red situados en el perímetro entre redes internas y externas.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-13584](https://www.cve.org/CVERecord?id=CVE-2026-13584) | Alta | No | Mitsubishi Electric |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/falta-de-integridad-de-los-mensajes-durante-la-transmision-en-productos-de).
