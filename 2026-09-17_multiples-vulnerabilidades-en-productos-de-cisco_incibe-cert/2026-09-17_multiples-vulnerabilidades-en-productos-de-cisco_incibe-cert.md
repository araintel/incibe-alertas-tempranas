---
titulo: "Múltiples vulnerabilidades en productos de Cisco"
slug: "multiples-vulnerabilidades-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-09-17 00:00:00"
fecha_publicacion_iso: "2026-09-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Cisco", "Denegación de servicio - DoS - DDoS", "Divulgación de información", "Inyección", "Path Traversal", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-20079", "CVE-2026-20130", "CVE-2026-20176", "CVE-2026-20192", "CVE-2026-20194", "CVE-2026-20211", "CVE-2026-20234", "CVE-2026-20237", "CVE-2026-20242", "CVE-2026-20282", "CVE-2026-20283", "CVE-2026-20284", "CVE-2026-20287", "CVE-2026-20305", "CVE-2026-20306", "CVE-2026-20307", "CVE-2026-20316", "CVE-2026-20322", "CVE-2026-20324", "CVE-2026-20325", "CVE-2026-20326", "CVE-2026-20329", "CVE-2026-20330", "CVE-2026-20331", "CVE-2026-20332", "CVE-2026-20333", "CVE-2026-20334", "CVE-2026-20335", "CVE-2026-20336", "CVE-2026-20340", "CVE-2026-20341", "CVE-2026-20342", "CVE-2026-20343", "CVE-2026-20344", "CVE-2026-20360", "CVE-2026-20361", "CVE-2026-76409", "CVE-2026-76412", "CVE-2026-76413", "CVE-2026-76420", "CVE-2026-76423", "CVE-2026-76424", "CVE-2026-76425", "CVE-2026-76426", "CVE-2026-76427", "CVE-2026-76428", "CVE-2026-76460"]
territorio: "Internacional"
identificador: "INCIBE-2026-643"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-15"
---


**INCIBE-CERT publicó el 17 de septiembre de 2026 el aviso INCIBE-2026-643 de importancia crítica (5 sobre 5).**

## Recursos afectados

Identity Services Engine (ISE) e ISE Passive Identity Connector (ISE-PIC):3.0 y anteriores;

3.1, anteriores a 3.1 Patch 12;

3.2, anteriores a 3.2 Patch 11;

3.3, anteriores a 3.3 Patch 12;

3.4, anteriores a 3.4 Patch 7;

3.5, anteriores a 3.5 Patch 4.

Secure Firewall Adaptive Security Appliance (ASA) Software:9.16 y anteriores;

9.18;

9.20;

9.22;

9.23;

9.24.

Secure Firewall Threat Defense (FTD) Software y Secure Firewall Management Center (FMC) Software:7.0 y anteriores;

7.2;

7.4;

7.6;

7.7;

10.0;

10.1.

Nexus Dashboard:versiones 4.3 y anteriores.

BroadWorks CommPilot Application Software.

ThousandEyes Virtual Appliance.

## Descripción

Cisco ha publicado 79 vulnerabilidades: 45 de severidad crítica, 10 de severidad alta y 24 de severidad media que, en caso de ser explotadas, podrían permitir la ejecución remota de código o comandos con privilegios de root, la omisión de controles de autenticación y autorización, el acceso o modificación de información sensible, inyecciones SQL, XML o de comandos, path traversal, la carga y escritura arbitraria de archivos, Server-Side Request Forgery (SSRF) o denegación de servicio (DoS).

Cisco ha confirmado la explotación activa de la vulnerabilidad crítica [CVE-2026-76460](https://www.cve.org/CVERecord?id=CVE-2026-76460). Además, el fabricante ha relacionado esta publicación con la explotación activa de [CVE-2026-20079](https://www.cve.org/CVERecord?id=CVE-2026-20079) y [CVE-2026-20316](https://www.cve.org/CVERecord?id=CVE-2026-20316), divulgadas anteriormente. Todas ellas parcheadas.

## Solución

Cisco ISE e ISE-PIC:3.0 y anteriores: migrar a una versión corregida;

3.1: 3.1 Patch 12;

3.2: 3.2 Patch 11;

3.3: 3.3 Patch 12;

3.4: 3.4 Patch 7;

3.5: 3.5 Patch 4.

Cisco Secure Firewall ASA Software:9.16 y anteriores: 9.16.4.103;

9.18: 9.18.4.94;

9.20: 9.20.4.49;

9.22: 9.22.3.26;

9.23: 9.23.1.47;

9.24: 9.24.1.26.

Cisco Secure FTD Software y Secure FMC Software:7.0 y anteriores: 7.0.10;

7.2: 7.2.12;

7.4: 7.4.8;

7.6: 7.6.6;

7.7: 7.7.13;

10.0: 10.0.2;

10.1: 10.1.0.

Cisco Nexus Dashboard:4.2 y anteriores: migrar a una versión corregida;

4.3: 4.3.1.175.

Para BroadWorks CommPilot Application Software y ThousandEyes Virtual Appliance, así como para configuraciones concretas no cubiertas por las versiones anteriores, se recomienda consultar el aviso correspondiente y utilizar la herramienta Cisco Software Checker.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-20130](https://www.cve.org/CVERecord?id=CVE-2026-20130) | Crítica | No | CISCO |
| [CVE-2026-20192](https://www.cve.org/CVERecord?id=CVE-2026-20192) | Crítica | No | CISCO |
| [CVE-2026-20194](https://www.cve.org/CVERecord?id=CVE-2026-20194) | Crítica | No | CISCO |
| [CVE-2026-20234](https://www.cve.org/CVERecord?id=CVE-2026-20234) | Crítica | No | CISCO |
| [CVE-2026-20237](https://www.cve.org/CVERecord?id=CVE-2026-20237) | Crítica | No | CISCO |
| [CVE-2026-20287](https://www.cve.org/CVERecord?id=CVE-2026-20287) | Crítica | No | CISCO |
| [CVE-2026-76423](https://www.cve.org/CVERecord?id=CVE-2026-76423) | Crítica | No | CISCO |
| [CVE-2026-76424](https://www.cve.org/CVERecord?id=CVE-2026-76424) | Crítica | No | CISCO |
| [CVE-2026-76425](https://www.cve.org/CVERecord?id=CVE-2026-76425) | Crítica | No | CISCO |
| [CVE-2026-76426](https://www.cve.org/CVERecord?id=CVE-2026-76426) | Crítica | No | CISCO |
| [CVE-2026-76427](https://www.cve.org/CVERecord?id=CVE-2026-76427) | Crítica | No | CISCO |
| [CVE-2026-76428](https://www.cve.org/CVERecord?id=CVE-2026-76428) | Crítica | No | CISCO |
| [CVE-2026-76460](https://www.cve.org/CVERecord?id=CVE-2026-76460) | Crítica | No | CISCO |
| [CVE-2026-20211](https://www.cve.org/CVERecord?id=CVE-2026-20211) | Crítica | No | CISCO |
| [CVE-2026-20176](https://www.cve.org/CVERecord?id=CVE-2026-20176) | Crítica | No | CISCO |
| [CVE-2026-20307](https://www.cve.org/CVERecord?id=CVE-2026-20307) | Crítica | No | CISCO |
| [CVE-2026-20282](https://www.cve.org/CVERecord?id=CVE-2026-20282) | Crítica | No | CISCO |
| [CVE-2026-20283](https://www.cve.org/CVERecord?id=CVE-2026-20283) | Crítica | No | CISCO |
| [CVE-2026-20284](https://www.cve.org/CVERecord?id=CVE-2026-20284) | Crítica | No | CISCO |
| [CVE-2026-20305](https://www.cve.org/CVERecord?id=CVE-2026-20305) | Crítica | No | CISCO |
| [CVE-2026-20306](https://www.cve.org/CVERecord?id=CVE-2026-20306) | Crítica | No | CISCO |
| [CVE-2026-20329](https://www.cve.org/CVERecord?id=CVE-2026-20329) | Crítica | No | CISCO |
| [CVE-2026-20330](https://www.cve.org/CVERecord?id=CVE-2026-20330) | Crítica | No | CISCO |
| [CVE-2026-20331](https://www.cve.org/CVERecord?id=CVE-2026-20331) | Crítica | No | CISCO |
| [CVE-2026-20332](https://www.cve.org/CVERecord?id=CVE-2026-20332) | Crítica | No | CISCO |
| [CVE-2026-20333](https://www.cve.org/CVERecord?id=CVE-2026-20333) | Crítica | No | CISCO |
| [CVE-2026-20334](https://www.cve.org/CVERecord?id=CVE-2026-20334) | Crítica | No | CISCO |
| [CVE-2026-20335](https://www.cve.org/CVERecord?id=CVE-2026-20335) | Crítica | No | CISCO |
| [CVE-2026-20336](https://www.cve.org/CVERecord?id=CVE-2026-20336) | Crítica | No | CISCO |
| [CVE-2026-20324](https://www.cve.org/CVERecord?id=CVE-2026-20324) | Crítica | No | CISCO |
| [CVE-2026-20242](https://www.cve.org/CVERecord?id=CVE-2026-20242) | Crítica | No | CISCO |
| [CVE-2026-20344](https://www.cve.org/CVERecord?id=CVE-2026-20344) | Crítica | No | CISCO |
| [CVE-2026-20341](https://www.cve.org/CVERecord?id=CVE-2026-20341) | Crítica | No | CISCO |
| [CVE-2026-20340](https://www.cve.org/CVERecord?id=CVE-2026-20340) | Crítica | No | CISCO |
| [CVE-2026-20342](https://www.cve.org/CVERecord?id=CVE-2026-20342) | Crítica | No | CISCO |
| [CVE-2026-20343](https://www.cve.org/CVERecord?id=CVE-2026-20343) | Crítica | No | CISCO |
| [CVE-2026-76412](https://www.cve.org/CVERecord?id=CVE-2026-76412) | Crítica | No | CISCO |
| [CVE-2026-76413](https://www.cve.org/CVERecord?id=CVE-2026-76413) | Crítica | No | CISCO |
| [CVE-2026-76420](https://www.cve.org/CVERecord?id=CVE-2026-76420) | Crítica | No | CISCO |
| [CVE-2026-20322](https://www.cve.org/CVERecord?id=CVE-2026-20322) | Crítica | No | CISCO |
| [CVE-2026-20325](https://www.cve.org/CVERecord?id=CVE-2026-20325) | Crítica | No | CISCO |
| [CVE-2026-20326](https://www.cve.org/CVERecord?id=CVE-2026-20326) | Crítica | No | CISCO |
| [CVE-2026-20360](https://www.cve.org/CVERecord?id=CVE-2026-20360) | Crítica | No | CISCO |
| [CVE-2026-20361](https://www.cve.org/CVERecord?id=CVE-2026-20361) | Crítica | No | CISCO |
| [CVE-2026-76409](https://www.cve.org/CVERecord?id=CVE-2026-76409) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-15).
