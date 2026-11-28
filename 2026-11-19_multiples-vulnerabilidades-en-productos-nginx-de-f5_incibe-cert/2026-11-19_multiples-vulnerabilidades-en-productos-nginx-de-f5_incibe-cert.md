---
titulo: "Múltiples vulnerabilidades en productos NGINX de F5"
slug: "multiples-vulnerabilidades-en-productos-nginx-de-f5"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "DNS", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-113425", "CVE-2026-121810", "CVE-2026-123007", "CVE-2026-123633", "CVE-2026-123634"]
territorio: "Internacional"
identificador: "INCIBE-2026-914"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-nginx-de-f5"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-914 de importancia crítica (5 sobre 5).**

## Recursos afectados

NGINX Open Source hasta 1.31.8, incluidas las versiones de la rama estable hasta 1.30.6. La primera versión afectada depende del módulo y de la vulnerabilidad.

NGINX Plus, incluidas versiones de R33 a R36, según el CVE, y versiones de R37 anteriores a la corrección de su línea.

## Descripción

Xint.io, Rapid7, Wiz Research e Ikotas Labs figuran entre los investigadores reconocidos por F5. La actualización extraordinaria corrige 10 vulnerabilidades, 5 de severidad crítica, 1 alta y 4 medias, según CVSS 4.0. Los 5 fallos críticos podrían permitir a un atacante sin autenticar interrumpir el servicio y, en determinadas configuraciones, ejecutar código con los permisos del proceso de trabajo de NGINX.

## Solución

NGINX Open Source: actualizar a 1.30.7 en la rama estable o a 1.31.9 en la rama principal, o a una versión posterior de la rama correspondiente.

NGINX Plus R37: instalar 37.0.8.1 o 37.3.0.1, según la línea desplegada. Para ramas anteriores, consultar la matriz de versiones de F5 y migrar a una versión corregida.

Priorizar los servidores expuestos a Internet. Si la actualización debe aplazarse, desactivar HTTP/2 en los servicios expuestos mitiga [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) y [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633). Los fallos de HTTP/3, DNS y del proxy de correo requieren sus respectivas correcciones.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007) | Crítica | No | F5 |
| [CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633) | Crítica | No | F5 |
| [CVE-2026-121810](https://www.cve.org/CVERecord?id=CVE-2026-121810) | Crítica | No | F5 |
| [CVE-2026-123634](https://www.cve.org/CVERecord?id=CVE-2026-123634) | Crítica | No | F5 |
| [CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425) | Crítica | No | F5 |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-nginx-de-f5).
