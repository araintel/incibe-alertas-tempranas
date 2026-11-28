---
titulo: "Múltiples vulnerabilidades en productos de Oracle (Java4Shell)"
slug: "multiples-vulnerabilidades-en-productos-de-oracle-java4shell"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-18 00:00:00"
fecha_publicacion_iso: "2026-11-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Certificado", "Código arbitrario", "Confidencialidad", "Control de acceso", "Criptografía", "Datos", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Divulgación de información", "Integridad", "Inyección", "Java", "Librerías de Software", "Oracle", "RCE", "Remoto", "Suplantación"]
cve: ["CVE-2026-10050", "CVE-2026-101356", "CVE-2026-101691", "CVE-2026-111497", "CVE-2026-114784", "CVE-2026-114785", "CVE-2026-114819", "CVE-2026-114820", "CVE-2026-114822", "CVE-2026-114824", "CVE-2026-114826", "CVE-2026-114835", "CVE-2026-114847", "CVE-2026-114848", "CVE-2026-114849", "CVE-2026-114850", "CVE-2026-114856", "CVE-2026-114862", "CVE-2026-114863", "CVE-2026-114880", "CVE-2026-114881", "CVE-2026-114924", "CVE-2026-114925", "CVE-2026-114934", "CVE-2026-114938", "CVE-2026-114952", "CVE-2026-114956", "CVE-2026-114978", "CVE-2026-114980", "CVE-2026-115047", "CVE-2026-115048", "CVE-2026-115050", "CVE-2026-115080", "CVE-2026-115086", "CVE-2026-115089", "CVE-2026-115139", "CVE-2026-115557", "CVE-2026-1229", "CVE-2026-127324", "CVE-2026-127325", "CVE-2026-127326", "CVE-2026-127327", "CVE-2026-127362", "CVE-2026-127369", "CVE-2026-41889", "CVE-2026-8763", "CVE-2026-91456", "CVE-2026-91469", "CVE-2026-91470", "CVE-2026-91500", "CVE-2026-91507", "CVE-2026-91510", "CVE-2026-91561", "CVE-2026-91569", "CVE-2026-91570", "CVE-2026-91583", "CVE-2026-91585", "CVE-2026-91618"]
territorio: "Internacional"
identificador: "INCIBE-2026-910"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-oracle-java4shell"
---


**INCIBE-CERT publicó el 18 de noviembre de 2026 el aviso INCIBE-2026-910 de importancia crítica (5 sobre 5).**

## Recursos afectados

[CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) (Java4Shell) afecta a las siguientes versiones de Oracle cuando la máquina virtual utiliza la descodificación acelerada de Base64 en procesadores x86-64 con las extensiones AVX-512 VBMI y BW:

Oracle Java SE: 8u511b33-perf, 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 y 27.0.1.0.3.

Oracle GraalVM for JDK: 17.0.21.0.3 y 21.0.13.0.3.

Oracle GraalVM Enterprise Edition: 21.3.20.0.3.

El boletín mensual también incluye productos de bases de datos, APEX, REST Data Services, Application Testing Suite, Commerce, Communications, Construction and Engineering, E-Business Suite, Enterprise Manager, Financial Services, Fusion Middleware, Analytics, Hyperion, JD Edwards, MySQL, PeopleSoft, Siebel CRM, Supply Chain y Virtualization. La afectación concreta depende del producto, su versión y el CVE. Consultar la relación de productos y versiones de Oracle.

## Descripción

Atención especial a [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) (Java4Shell)

Albert Yang y Quang Luong (Calif.io) han informado sobre una vulnerabilidad en la descodificación de Base64 de Java. En los sistemas afectados, una aplicación que procese datos externos con la función vulnerable podría bloquearse. En determinadas condiciones, un atacante remoto sin credenciales también podría ejecutar código con los permisos del proceso Java. A 18/11/2026 existen demostraciones técnicas, pero las fuentes consultadas no confirman explotación en ataques reales contra estos productos.

Oracle asigna a Java4Shell una severidad alta, con 8,1 en CVSS 3.1, aunque los investigadores la valoran como crítica, con 9,2 en CVSS 4.0.

Atención especial también a [CVE-2026-114952](https://www.cve.org/CVERecord?id=CVE-2026-114952) por su fácil explotabilidad.

Alcance de la actualización de noviembre

Oracle ha publicado 655 parches para 640 vulnerabilidades: 57 de severidad crítica, 245 altas, 268 medias y 70 bajas. Según el producto, su explotación podría permitir tomar el control de servicios, consultar o alterar datos críticos, eludir la autenticación o interrumpir aplicaciones.

## Solución

Prioridad de actualización para Java4Shell

Identificar las aplicaciones que ejecutan las versiones afectadas, empezando por los servicios expuestos a Internet. Revisar también los productos que incorporan su propia máquina virtual Java. Instalar la corrección correspondiente a cada rama:

Oracle JDK 17: 17.0.21.1+4.

Oracle JDK 21: 21.0.13.1+4.

Oracle JDK 25: 25.0.5.1+4.

Oracle JDK 27: 27.0.1.1+4.

Java SE 8 de la rama de rendimiento y GraalVM: aplicar la actualización específica de la distribución indicada por Oracle en My Oracle Support.

Reiniciar los servicios afectados y comprobar qué versión de la máquina virtual utiliza realmente cada aplicación. Si la actualización debe aplazarse, el Centro Canadiense de Ciberseguridad contempla aislar temporalmente las aplicaciones expuestas o desactivar AVX-512 con la opción -XX:UseAVX=2. Validar la medida en la instalación y aplicar posteriormente el parche.

Resto de productos

Localizar cada producto y versión en la tabla de actualizaciones de Oracle. La columna Patch Availability Document enlaza las instrucciones específicas. Revisar también las alertas de octubre a las que remite el fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) | Crítica/Alta | No | ORACLE |
| [CVE-2026-114819](https://www.cve.org/CVERecord?id=CVE-2026-114819) | Crítica | No | ORACLE |
| [CVE-2026-114848](https://www.cve.org/CVERecord?id=CVE-2026-114848) | Crítica | No | ORACLE |
| [CVE-2026-114822](https://www.cve.org/CVERecord?id=CVE-2026-114822) | Crítica | No | ORACLE |
| [CVE-2026-114849](https://www.cve.org/CVERecord?id=CVE-2026-114849) | Crítica | No | ORACLE |
| [CVE-2026-114850](https://www.cve.org/CVERecord?id=CVE-2026-114850) | Crítica | No | ORACLE |
| [CVE-2026-114847](https://www.cve.org/CVERecord?id=CVE-2026-114847) | Crítica | No | ORACLE |
| [CVE-2026-114856](https://www.cve.org/CVERecord?id=CVE-2026-114856) | Crítica | No | ORACLE |
| [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497) | Crítica | No | ORACLE |
| [CVE-2026-1229](https://www.cve.org/CVERecord?id=CVE-2026-1229) | Crítica | No | ORACLE |
| [CVE-2026-41889](https://www.cve.org/CVERecord?id=CVE-2026-41889) | Crítica | No | ORACLE |
| [CVE-2026-114820](https://www.cve.org/CVERecord?id=CVE-2026-114820) | Crítica | No | ORACLE |
| [CVE-2026-114880](https://www.cve.org/CVERecord?id=CVE-2026-114880) | Crítica | No | ORACLE |
| [CVE-2026-114924](https://www.cve.org/CVERecord?id=CVE-2026-114924) | Crítica | No | ORACLE |
| [CVE-2026-114925](https://www.cve.org/CVERecord?id=CVE-2026-114925) | Crítica | No | ORACLE |
| [CVE-2026-114863](https://www.cve.org/CVERecord?id=CVE-2026-114863) | Crítica | No | ORACLE |
| [CVE-2026-101691](https://www.cve.org/CVERecord?id=CVE-2026-101691) | Crítica | No | ORACLE |
| [CVE-2026-114881](https://www.cve.org/CVERecord?id=CVE-2026-114881) | Crítica | No | ORACLE |
| [CVE-2026-10050](https://www.cve.org/CVERecord?id=CVE-2026-10050) | Crítica | No | ORACLE |
| [CVE-2026-114835](https://www.cve.org/CVERecord?id=CVE-2026-114835) | Crítica | No | ORACLE |
| [CVE-2026-91500](https://www.cve.org/CVERecord?id=CVE-2026-91500) | Crítica | No | ORACLE |
| [CVE-2026-91510](https://www.cve.org/CVERecord?id=CVE-2026-91510) | Crítica | No | ORACLE |
| [CVE-2026-114824](https://www.cve.org/CVERecord?id=CVE-2026-114824) | Crítica | No | ORACLE |
| [CVE-2026-91569](https://www.cve.org/CVERecord?id=CVE-2026-91569) | Crítica | No | ORACLE |
| [CVE-2026-91570](https://www.cve.org/CVERecord?id=CVE-2026-91570) | Crítica | No | ORACLE |
| [CVE-2026-91583](https://www.cve.org/CVERecord?id=CVE-2026-91583) | Crítica | No | ORACLE |
| [CVE-2026-91456](https://www.cve.org/CVERecord?id=CVE-2026-91456) | Crítica | No | ORACLE |
| [CVE-2026-91470](https://www.cve.org/CVERecord?id=CVE-2026-91470) | Crítica | No | ORACLE |
| [CVE-2026-91585](https://www.cve.org/CVERecord?id=CVE-2026-91585) | Crítica | No | ORACLE |
| [CVE-2026-114826](https://www.cve.org/CVERecord?id=CVE-2026-114826) | Crítica | No | ORACLE |
| [CVE-2026-91561](https://www.cve.org/CVERecord?id=CVE-2026-91561) | Crítica | No | ORACLE |
| [CVE-2026-91469](https://www.cve.org/CVERecord?id=CVE-2026-91469) | Crítica | No | ORACLE |
| [CVE-2026-91507](https://www.cve.org/CVERecord?id=CVE-2026-91507) | Crítica | No | ORACLE |
| [CVE-2026-91618](https://www.cve.org/CVERecord?id=CVE-2026-91618) | Crítica | No | ORACLE |
| [CVE-2026-8763](https://www.cve.org/CVERecord?id=CVE-2026-8763) | Crítica | No | ORACLE |
| [CVE-2026-114784](https://www.cve.org/CVERecord?id=CVE-2026-114784) | Crítica | No | ORACLE |
| [CVE-2026-114978](https://www.cve.org/CVERecord?id=CVE-2026-114978) | Crítica | No | ORACLE |
| [CVE-2026-115048](https://www.cve.org/CVERecord?id=CVE-2026-115048) | Crítica | No | ORACLE |
| [CVE-2026-115047](https://www.cve.org/CVERecord?id=CVE-2026-115047) | Crítica | No | ORACLE |
| [CVE-2026-115080](https://www.cve.org/CVERecord?id=CVE-2026-115080) | Crítica | No | ORACLE |
| [CVE-2026-115089](https://www.cve.org/CVERecord?id=CVE-2026-115089) | Crítica | No | ORACLE |
| [CVE-2026-115086](https://www.cve.org/CVERecord?id=CVE-2026-115086) | Crítica | No | ORACLE |
| [CVE-2026-114785](https://www.cve.org/CVERecord?id=CVE-2026-114785) | Crítica | No | ORACLE |
| [CVE-2026-115139](https://www.cve.org/CVERecord?id=CVE-2026-115139) | Crítica | No | ORACLE |
| [CVE-2026-114956](https://www.cve.org/CVERecord?id=CVE-2026-114956) | Crítica | No | ORACLE |
| [CVE-2026-127362](https://www.cve.org/CVERecord?id=CVE-2026-127362) | Crítica | No | ORACLE |
| [CVE-2026-127369](https://www.cve.org/CVERecord?id=CVE-2026-127369) | Crítica | No | ORACLE |
| [CVE-2026-115050](https://www.cve.org/CVERecord?id=CVE-2026-115050) | Crítica | No | ORACLE |
| [CVE-2026-115557](https://www.cve.org/CVERecord?id=CVE-2026-115557) | Crítica | No | ORACLE |
| [CVE-2026-114952](https://www.cve.org/CVERecord?id=CVE-2026-114952) | Crítica | No | ORACLE |
| [CVE-2026-114934](https://www.cve.org/CVERecord?id=CVE-2026-114934) | Crítica | No | ORACLE |
| [CVE-2026-114862](https://www.cve.org/CVERecord?id=CVE-2026-114862) | Crítica | No | ORACLE |
| [CVE-2026-114980](https://www.cve.org/CVERecord?id=CVE-2026-114980) | Crítica | No | ORACLE |
| [CVE-2026-127324](https://www.cve.org/CVERecord?id=CVE-2026-127324) | Crítica | No | ORACLE |
| [CVE-2026-127325](https://www.cve.org/CVERecord?id=CVE-2026-127325) | Crítica | No | ORACLE |
| [CVE-2026-127326](https://www.cve.org/CVERecord?id=CVE-2026-127326) | Crítica | No | ORACLE |
| [CVE-2026-127327](https://www.cve.org/CVERecord?id=CVE-2026-127327) | Crítica | No | ORACLE |
| [CVE-2026-101356](https://www.cve.org/CVERecord?id=CVE-2026-101356) | Crítica | No | ORACLE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-oracle-java4shell).
