---
titulo: "Múltiples vulnerabilidades en Jenkins"
slug: "multiples-vulnerabilidades-en-jenkins"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-06 00:00:00"
fecha_publicacion_iso: "2026-08-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Aviso", "Código arbitrario", "Path Traversal", "RCE", "XSS"]
cve: ["CVE-2026-70426", "CVE-2026-70427", "CVE-2026-70428", "CVE-2026-70429", "CVE-2026-70430", "CVE-2026-70431", "CVE-2026-70432", "CVE-2026-70433", "CVE-2026-70434", "CVE-2026-70436", "CVE-2026-70437", "CVE-2026-70438", "CVE-2026-70439", "CVE-2026-70441", "CVE-2026-70442", "CVE-2026-70443", "CVE-2026-70444", "CVE-2026-70445", "CVE-2026-70446", "CVE-2026-70447", "CVE-2026-70448"]
territorio: "Internacional"
identificador: "INCIBE-2026-536"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-jenkins-0"
---


**INCIBE-CERT publicó el 6 de agosto de 2026 el aviso INCIBE-2026-536 de importancia crítica (5 sobre 5).**

## Recursos afectados

Jenkins weekly hasta la versión 2.575;

Jenkins LTS hasta la versión 2.568.1;

AWS CodeBuild Plugin ≤ 0.59;

CodeSonar Plugin ≤ 3.6.0;

External Workspace Manager Plugin ≤ 1.4.1;

Google Chat Notification Plugin ≤ 166.ve6b_de280f2e8;

HCL AppScan Plugin ≤ 1.8.3;

Horreum Plugin ≤ 0.16.162.v33b_4a_a_b_5f828;

Ivy Report Plugin ≤ 1.2;

Multijob Plugin ≤ 669.v9d96a_d9c71b_0;

Parameterized Remote Trigger Plugin ≤ 3.2.2;

Qualys Container Scanning Connector Plugin ≤ 1.8.0.5;

Sauce OnDemand Plugin ≤ 2.2.0;

SCM-Manager Plugin ≤ 1.11.1;

Summary Display Plugin ≤ 1.15;

Violation Comments to GitLab Plugin ≤ 2.62.0;

Webhook Secret Credentials Provider Plugin ≤ 16.v0cfa_f0215cf5;

XML Job to Job DSL Plugin ≤ 0.1.13.

## Descripción

Jenkins ha publicado 22 vulnerabilidades: 1 de severidad crítica, 8 de severidad alta, 11 de severidad media y 2 de severidad baja, que afectan tanto al núcleo de Jenkins como a diversos plugins oficiales. La explotación de estas vulnerabilidades podría permitir a un atacante ejecutar código arbitrario en el controlador de Jenkins, eludir mecanismos de seguridad, escribir archivos en ubicaciones arbitrarias, elevar privilegios, acceder a información sensible, realizar ataques de recorrido de directorios, XXE o XSS, así como enumerar credenciales y acceder a recursos sin autorización, dependiendo de la vulnerabilidad explotada y de los permisos disponibles.

## Solución

El fabricante recomienda actualizar los componentes afectados a las siguientes versiones corregidas:

Jenkins weekly 2.576;

Jenkins LTS 2.568.2;

External Workspace Manager Plugin 1.4.2;

HCL AppScan Plugin 1.8.4;

Multijob Plugin 677.v7ffc23d6a_4c2;

SCM-Manager Plugin 1.12.1;

Webhook Secret Credentials Provider Plugin 32.v09c9b_522f0a_8.

En el momento de la publicación del aviso no existen actualizaciones disponibles para los siguientes plugins afectados:

AWS CodeBuild Plugin;

CodeSonar Plugin;

Google Chat Notification Plugin;

Horreum Plugin;

Ivy Report Plugin;

Parameterized Remote Trigger Plugin;

Qualys Container Scanning Connector Plugin;

Sauce OnDemand Plugin;

Summary Display Plugin;

Violation Comments to GitLab Plugin;

XML Job to Job DSL Plugin.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-70426](https://www.cve.org/CVERecord?id=CVE-2026-70426) | Crítica | No | Jenkins |
| [CVE-2026-70427](https://www.cve.org/CVERecord?id=CVE-2026-70427) | Alta | No | Jenkins |
| [CVE-2026-70428](https://www.cve.org/CVERecord?id=CVE-2026-70428) | Alta | No | Jenkins |
| [CVE-2026-70429](https://www.cve.org/CVERecord?id=CVE-2026-70429) | Alta | No | Jenkins |
| [CVE-2026-70431](https://www.cve.org/CVERecord?id=CVE-2026-70431) | Alta | No | Jenkins |
| [CVE-2026-70432](https://www.cve.org/CVERecord?id=CVE-2026-70432) | Alta | No | Jenkins |
| [CVE-2026-70448](https://www.cve.org/CVERecord?id=CVE-2026-70448) | Alta | No | Jenkins |
| [CVE-2026-70441](https://www.cve.org/CVERecord?id=CVE-2026-70441) | Alta | No | Jenkins |
| [CVE-2026-70448](https://www.cve.org/CVERecord?id=CVE-2026-70448) | Alta | No | Jenkins |
| [CVE-2026-70433](https://www.cve.org/CVERecord?id=CVE-2026-70433) | Media | No | Jenkins |
| [CVE-2026-70434](https://www.cve.org/CVERecord?id=CVE-2026-70434) | Media | No | Jenkins |
| [CVE-2026-70436](https://www.cve.org/CVERecord?id=CVE-2026-70436) | Media | No | Jenkins |
| [CVE-2026-70438](https://www.cve.org/CVERecord?id=CVE-2026-70438) | Media | No | Jenkins |
| [CVE-2026-70439](https://www.cve.org/CVERecord?id=CVE-2026-70439) | Media | No | Jenkins |
| [CVE-2026-70442](https://www.cve.org/CVERecord?id=CVE-2026-70442) | Media | No | Jenkins |
| [CVE-2026-70443](https://www.cve.org/CVERecord?id=CVE-2026-70443) | Media | No | Jenkins |
| [CVE-2026-70444](https://www.cve.org/CVERecord?id=CVE-2026-70444) | Media | No | Jenkins |
| [CVE-2026-70445](https://www.cve.org/CVERecord?id=CVE-2026-70445) | Media | No | Jenkins |
| [CVE-2026-70446](https://www.cve.org/CVERecord?id=CVE-2026-70446) | Media | No | Jenkins |
| [CVE-2026-70447](https://www.cve.org/CVERecord?id=CVE-2026-70447) | Media | No | Jenkins |
| [CVE-2026-70430](https://www.cve.org/CVERecord?id=CVE-2026-70430) | Baja | No | Jenkins |
| [CVE-2026-70437](https://www.cve.org/CVERecord?id=CVE-2026-70437) | Baja | No | Jenkins |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-jenkins-0).
