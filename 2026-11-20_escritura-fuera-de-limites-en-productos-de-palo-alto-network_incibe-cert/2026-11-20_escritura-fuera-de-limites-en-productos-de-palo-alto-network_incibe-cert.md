---
titulo: "Escritura fuera de límites en productos de Palo Alto Networks"
slug: "escritura-fuera-de-limites-en-productos-de-palo-alto-networks"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-20 00:00:00"
fecha_publicacion_iso: "2026-11-20T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Desbordamiento", "Java", "Librerías de Software", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-114938"]
territorio: "Internacional"
identificador: "INCIBE-2026-929"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-productos-de-palo-alto-networks-0"
---


**INCIBE-CERT publicó el 20 de noviembre de 2026 el aviso INCIBE-2026-929 de importancia crítica (5 sobre 5).**

## Recursos afectados

Idira - Privilege Threat Analytics: 14.6.0 a 14.6.3, todas las versiones 15.0 y 15.2.0 a 15.2.2.

Idira - Remote Access Connector anterior a 1.1.1002202 e Idira - Remote Access Connector CLI anterior a 1.1.3701.

Idira - Secure Access with an HTML5 Gateway, en instalaciones locales: 15.0.3.0 a 15.0.3.20 y 15.2.2.0 a 15.2.2.16.

## Descripción

Palo Alto Networks ha publicado el alcance de 1 vulnerabilidad de severidad crítica en el componente Java que utilizan varios productos Idira. Si una aplicación afectada procesa datos Base64 de origen no fiable en un sistema con la aceleración de hardware vulnerable, un atacante remoto sin credenciales podría ejecutar código con los permisos de la aplicación.

## Solución

Privilege Threat Analytics: actualizar la rama 14.6 a 14.6.4 o 15.2.3. Para las ramas 15.0 y 15.2 afectadas, instalar 15.2.3 o posterior.

Remote Access Connector: actualizar a 1.1.1002202 o posterior. Para Remote Access Connector CLI, instalar 1.1.3701 o posterior.

Secure Access with an HTML5 Gateway en instalaciones locales: actualizar la rama 15.0.3 a 15.0.3.21 o 15.2.2.17, y la rama 15.2.2 a 15.2.2.17 o posterior.

Palo Alto Networks gestiona directamente las correcciones de ADEM Infrastructure, Prisma Access - MSP, Prisma AIRS, Idira - EPM SaaS, Idira - Remote Access e Idira - Secure Access with an HTML5 Gateway en la nube. El cliente no necesita intervenir en esos servicios.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) | Crítica | No | PALO ALTO NETWORKS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-productos-de-palo-alto-networks-0).
