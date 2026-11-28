---
titulo: "Múltiples vulnerabilidades en productos de HPE Networking"
slug: "multiples-vulnerabilidades-en-productos-de-hpe-networking"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Control de acceso", "Desbordamiento", "HP", "Inyección", "Punto de acceso", "RCE", "Vulnerabilidad", "Wifi"]
cve: ["CVE-2026-79844", "CVE-2026-79846", "CVE-2026-79847", "CVE-2026-79848", "CVE-2026-79849", "CVE-2026-79850", "CVE-2026-79851", "CVE-2026-79852", "CVE-2026-79853", "CVE-2026-79854", "CVE-2026-79855", "CVE-2026-79856", "CVE-2026-79857", "CVE-2026-79858", "CVE-2026-79859", "CVE-2026-79860", "CVE-2026-79861", "CVE-2026-79862", "CVE-2026-79863", "CVE-2026-79864", "CVE-2026-79865", "CVE-2026-79866", "CVE-2026-79867", "CVE-2026-79868", "CVE-2026-79869", "CVE-2026-79870", "CVE-2026-79871", "CVE-2026-79872", "CVE-2026-79873", "CVE-2026-79874", "CVE-2026-79875", "CVE-2026-79876", "CVE-2026-95787"]
territorio: "Internacional"
identificador: "INCIBE-2026-922"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-networking"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-922 de importancia crítica (5 sobre 5).**

## Recursos afectados

Mobility Conductors, Mobility Controllers, Mobility Gateways administrados por HPE Networking Central, puntos de acceso AOS-10 (AOS-AP) y puntos de acceso Instant AOS-8 (AOS-IAP).

AOS-10: hasta 10.8.1.1 en la rama 10.8, 10.7.2.6 en la rama 10.7 y 10.4.1.13 en la rama 10.4.

AOS-8: hasta 8.13.3.0 en la rama 8.13 y 8.10.0.23 en la rama 8.10. Los puntos de acceso AP-5xx en entornos FIPS tienen una versión corregida específica.

Aruba AirWave Software. HPE prevé publicar el detalle de las versiones afectadas en el boletín del 25 de noviembre.

## Descripción

HPE Networking ha revisado su boletín de AOS-8 y AOS-10, que comprende 76 vulnerabilidades, 33 de severidad crítica, 33 altas, 9 medias y 1 baja. Su explotación podría permitir ejecutar código sin autenticación, obtener acceso administrativo, leer o modificar datos o interrumpir el servicio.

HPE también ha anticipado un fallo independiente en Aruba AirWave que podría permitir eludir la autenticación de forma remota. La severidad, las versiones afectadas y las versiones corregidas de AirWave están pendientes de publicación.

## Solución

AOS-10. Actualizar como mínimo a 10.8.1.2, 10.7.2.7 o 10.4.1.14, según la rama.

AOS-8. Actualizar como mínimo a 8.13.3.1 o 8.10.0.24, según la rama. Los puntos de acceso AP-5xx en entornos FIPS requieren 8.13.3.2 FIPS o posterior.

Medida temporal para AOS. Restringir la administración web y por línea de comandos a una VLAN dedicada o aplicar reglas de cortafuegos que limiten el acceso. Registrar la actividad administrativa.

Aruba AirWave. Identificar los despliegues y consultar el preaviso HPESBNW05185 para conocer las versiones que HPE recomiende actualizar el 25 de noviembre.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-79844](https://www.cve.org/CVERecord?id=CVE-2026-79844) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-95787](https://www.cve.org/CVERecord?id=CVE-2026-95787) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79846](https://www.cve.org/CVERecord?id=CVE-2026-79846) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79847](https://www.cve.org/CVERecord?id=CVE-2026-79847) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79848](https://www.cve.org/CVERecord?id=CVE-2026-79848) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79849](https://www.cve.org/CVERecord?id=CVE-2026-79849) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79850](https://www.cve.org/CVERecord?id=CVE-2026-79850) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79851](https://www.cve.org/CVERecord?id=CVE-2026-79851) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79852](https://www.cve.org/CVERecord?id=CVE-2026-79852) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79853](https://www.cve.org/CVERecord?id=CVE-2026-79853) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79854](https://www.cve.org/CVERecord?id=CVE-2026-79854) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79855](https://www.cve.org/CVERecord?id=CVE-2026-79855) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79856](https://www.cve.org/CVERecord?id=CVE-2026-79856) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79857](https://www.cve.org/CVERecord?id=CVE-2026-79857) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79858](https://www.cve.org/CVERecord?id=CVE-2026-79858) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79859](https://www.cve.org/CVERecord?id=CVE-2026-79859) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79860](https://www.cve.org/CVERecord?id=CVE-2026-79860) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79861](https://www.cve.org/CVERecord?id=CVE-2026-79861) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79862](https://www.cve.org/CVERecord?id=CVE-2026-79862) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79863](https://www.cve.org/CVERecord?id=CVE-2026-79863) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79864](https://www.cve.org/CVERecord?id=CVE-2026-79864) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79865](https://www.cve.org/CVERecord?id=CVE-2026-79865) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79866](https://www.cve.org/CVERecord?id=CVE-2026-79866) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79867](https://www.cve.org/CVERecord?id=CVE-2026-79867) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79868](https://www.cve.org/CVERecord?id=CVE-2026-79868) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79869](https://www.cve.org/CVERecord?id=CVE-2026-79869) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79870](https://www.cve.org/CVERecord?id=CVE-2026-79870) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79871](https://www.cve.org/CVERecord?id=CVE-2026-79871) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79872](https://www.cve.org/CVERecord?id=CVE-2026-79872) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79873](https://www.cve.org/CVERecord?id=CVE-2026-79873) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79874](https://www.cve.org/CVERecord?id=CVE-2026-79874) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79875](https://www.cve.org/CVERecord?id=CVE-2026-79875) | Crítica | No | HEWLETT PACKARD ENTERPRISE |
| [CVE-2026-79876](https://www.cve.org/CVERecord?id=CVE-2026-79876) | Crítica | No | HEWLETT PACKARD ENTERPRISE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-hpe-networking).
