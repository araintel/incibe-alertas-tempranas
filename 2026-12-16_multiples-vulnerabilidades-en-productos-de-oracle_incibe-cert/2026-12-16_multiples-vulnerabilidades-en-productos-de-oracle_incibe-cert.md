---
titulo: "Múltiples vulnerabilidades en productos de Oracle"
slug: "multiples-vulnerabilidades-en-productos-de-oracle"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Desbordamiento", "Divulgación de información", "Integridad", "Oracle", "Path Traversal", "RCE", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-101356", "CVE-2026-101590", "CVE-2026-110879", "CVE-2026-111497", "CVE-2026-114820", "CVE-2026-119618", "CVE-2026-127430", "CVE-2026-127434", "CVE-2026-127436", "CVE-2026-127438", "CVE-2026-127448", "CVE-2026-127451", "CVE-2026-127454", "CVE-2026-127457", "CVE-2026-127463", "CVE-2026-127468", "CVE-2026-127470", "CVE-2026-127505", "CVE-2026-127506", "CVE-2026-127507", "CVE-2026-127566", "CVE-2026-127581", "CVE-2026-127583", "CVE-2026-129483", "CVE-2026-28808", "CVE-2026-33186", "CVE-2026-44973", "CVE-2026-47890", "CVE-2026-53914", "CVE-2026-58062", "CVE-2026-63073", "CVE-2026-65905", "CVE-2026-75595", "CVE-2026-78662", "CVE-2026-91403", "CVE-2026-98432"]
territorio: "Internacional"
identificador: "INCIBE-2026-1032"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-oracle-1"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1032 de importancia crítica (5 sobre 5).**

## Recursos afectados

Oracle Database Server presenta distintos intervalos de afectación según el componente.

XML Database (Oracle24Shell), versiones 19.3 a 19.32, 21.3 a 21.24 y 23.4.0 a 23.26.3.

Oracle Text, versiones 19.3 a 19.33, 21.3 a 21.24 y 23.4.0 a 23.26.4.

El boletín de diciembre también incluye los siguientes productos y versiones. Consultar la matriz de riesgos de cada familia para comprobar qué vulnerabilidades afectan a cada instalación.

Helidon, versiones 3.0.0 a 3.2.23, 4.0.0 a 4.5.7, 27.0.0 a 27.0.2.

JD Edwards EnterpriseOne Tools, versiones 9.2.0.0 a 9.2.26.6.

Management Cloud Engine, versión 26.1.0.0.3.

Oracle Access Manager, versiones 12.2.1.4.0, 14.1.2.1.0.

Oracle Agile Engineering Data Management, versión 6.2.1.

Oracle AI Database Private Agent Factory, versión 26.10.

Oracle Application Testing Suite, versión 13.3.0.1.

Oracle Autonomous Database Serverless, versiones 26.9.4.1-26ai, 26.9.4.2.

Oracle Autonomous Health Framework, versiones 26.5.2 a 26.11.

Oracle Backend for Microservices and AI, versión 2.1.1.

Oracle Business Intelligence Enterprise Edition, versiones 8.2.0.0.0, 12.2.1.4, 12.2.1.4.0, 26.1.0.0.0.

Oracle Business Process Management Suite, versiones 12.2.1.4.0, 14.1.2.0.0.

Oracle Commerce Guided Search / Oracle Commerce Experience Manager, versión 11.4.0.

Oracle Communications ASAP, versiones 7.4.0, 7.4.1, 8.0.0.

Oracle Communications Converged Application Server, versiones 8.2, 8.3.

Oracle Communications Diameter Signaling Router, versiones 9.0.0.0.0 a 9.3.0.0.0.

Oracle Communications EAGLE Application Processor, versiones 17.1, 18.0.

Oracle Communications EAGLE Element Management System, versión 47.0.0.2.0.

Oracle Communications EAGLE FTP Table Base Retrieval, versión 6.0.

Oracle Communications LSMS, versión 14.1.

Oracle Communications Network Analytics Data Director, versiones 25.1.200, 25.2.100, 25.2.200, 25.2.201, 25.2.202.

Oracle Communications Offline Mediation Controller, versiones 15.0.0.0.0, 15.0.1.0.0, 15.1.0.0.0, 15.2.0.0.0, 16.26.0.0.0.

Oracl…

## Descripción

Oracle ha publicado 305 parches de seguridad en su actualización de diciembre de 2026. Las matrices de riesgo recogen 281 vulnerabilidades distintas, 36 de severidad crítica, 140 altas, 89 medias y 16 bajas. Su explotación podría permitir a un atacante tomar el control de servicios, consultar o modificar datos protegidos e interrumpir su disponibilidad.

Destaca Oracle24Shell ([CVE-2026-127507](https://www.cve.org/CVERecord?id=CVE-2026-127507)), identificada por Taisic Yun, del equipo de investigación de Xint, en colaboración con Trend Micro Zero Day Initiative. Un atacante sin credenciales de la base de datos podría ejecutar código de forma remota si el componente XML Database resulta accesible a través del servicio de escucha de Oracle Net.

## Solución

Aplicar los parches de la actualización de seguridad de diciembre de 2026 correspondientes a cada producto. En la tabla Affected Products and Patch Information, localizar el producto y la versión instalada y consultar la columna Patch Availability Document para obtener las instrucciones de instalación.

Medidas prioritarias para Oracle Database Server

Revisar primero los servidores con XML Database accesible desde redes no confiables. Restringir el acceso a Oracle Net a los equipos que necesiten conectarse mientras se instalan las correcciones.

Para Oracle24Shell, actualizar la rama 19 a 19.33 o posterior y la rama 23 a 23.26.4 o posterior. En la rama 21, aplicar el parche de diciembre indicado por Oracle en el documento CPU465 de My Oracle Support.

Comprobar por separado la corrección de Oracle Text. Las versiones 19.33 y 23.26.4 siguen figurando entre las afectadas por [CVE-2026-127506](https://www.cve.org/CVERecord?id=CVE-2026-127506). Instalar también el parche correspondiente a este componente.

Verificar el inventario de parches de cada instalación y comprobar que las aplicaciones pueden conectarse a la base de datos.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-127507](https://www.cve.org/CVERecord?id=CVE-2026-127507) | Crítica | No | ORACLE |
| [CVE-2026-127506](https://www.cve.org/CVERecord?id=CVE-2026-127506) | Crítica | No | ORACLE |
| [CVE-2026-127505](https://www.cve.org/CVERecord?id=CVE-2026-127505) | Crítica | No | ORACLE |
| [CVE-2026-78662](https://www.cve.org/CVERecord?id=CVE-2026-78662) | Crítica | No | ORACLE |
| [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) | Crítica | No | ORACLE |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | ORACLE |
| [CVE-2026-53914](https://www.cve.org/CVERecord?id=CVE-2026-53914) | Crítica | No | ORACLE |
| [CVE-2026-119618](https://www.cve.org/CVERecord?id=CVE-2026-119618) | Crítica | No | ORACLE |
| [CVE-2026-63073](https://www.cve.org/CVERecord?id=CVE-2026-63073) | Crítica | No | ORACLE |
| [CVE-2026-28808](https://www.cve.org/CVERecord?id=CVE-2026-28808) | Crítica | No | ORACLE |
| [CVE-2026-44973](https://www.cve.org/CVERecord?id=CVE-2026-44973) | Crítica | No | ORACLE |
| [CVE-2026-101356](https://www.cve.org/CVERecord?id=CVE-2026-101356) | Crítica | No | ORACLE |
| [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820) | Crítica | No | ORACLE |
| [CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403) | Crítica | No | ORACLE |
| [CVE-2026-129483](https://www.cve.org/CVERecord?id=CVE-2026-129483) | Crítica | No | ORACLE |
| [CVE-2026-101590](https://www.cve.org/CVERecord?id=CVE-2026-101590) | Crítica | No | ORACLE |
| [CVE-2026-33186](https://www.cve.org/CVERecord?id=CVE-2026-33186) | Crítica | No | ORACLE |
| [CVE-2026-75595](https://www.cve.org/CVERecord?id=CVE-2026-75595) | Crítica | No | ORACLE |
| [CVE-2026-127470](https://www.cve.org/CVERecord?id=CVE-2026-127470) | Crítica | No | ORACLE |
| [CVE-2026-127430](https://www.cve.org/CVERecord?id=CVE-2026-127430) | Crítica | No | ORACLE |
| [CVE-2026-127468](https://www.cve.org/CVERecord?id=CVE-2026-127468) | Crítica | No | ORACLE |
| [CVE-2026-127448](https://www.cve.org/CVERecord?id=CVE-2026-127448) | Crítica | No | ORACLE |
| [CVE-2026-127451](https://www.cve.org/CVERecord?id=CVE-2026-127451) | Crítica | No | ORACLE |
| [CVE-2026-127454](https://www.cve.org/CVERecord?id=CVE-2026-127454) | Crítica | No | ORACLE |
| [CVE-2026-127463](https://www.cve.org/CVERecord?id=CVE-2026-127463) | Crítica | No | ORACLE |
| [CVE-2026-127438](https://www.cve.org/CVERecord?id=CVE-2026-127438) | Crítica | No | ORACLE |
| [CVE-2026-127434](https://www.cve.org/CVERecord?id=CVE-2026-127434) | Crítica | No | ORACLE |
| [CVE-2026-127457](https://www.cve.org/CVERecord?id=CVE-2026-127457) | Crítica | No | ORACLE |
| [CVE-2026-127436](https://www.cve.org/CVERecord?id=CVE-2026-127436) | Crítica | No | ORACLE |
| [CVE-2026-127566](https://www.cve.org/CVERecord?id=CVE-2026-127566) | Crítica | No | ORACLE |
| [CVE-2026-127581](https://www.cve.org/CVERecord?id=CVE-2026-127581) | Crítica | No | ORACLE |
| [CVE-2026-127583](https://www.cve.org/CVERecord?id=CVE-2026-127583) | Crítica | No | ORACLE |
| [CVE-2026-65905](https://www.cve.org/CVERecord?id=CVE-2026-65905) | Crítica | No | ORACLE |
| [CVE-2026-47890](https://www.cve.org/CVERecord?id=CVE-2026-47890) | Crítica | No | ORACLE |
| [CVE-2026-110879](https://www.cve.org/CVERecord?id=CVE-2026-110879) | Crítica | No | ORACLE |
| [CVE-2026-58062](https://www.cve.org/CVERecord?id=CVE-2026-58062) | Crítica | No | ORACLE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-oracle-1).
