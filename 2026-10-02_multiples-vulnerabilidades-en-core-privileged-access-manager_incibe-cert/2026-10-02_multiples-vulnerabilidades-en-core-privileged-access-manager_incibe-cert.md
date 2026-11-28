---
titulo: "Múltiples vulnerabilidades en Core Privileged Access Manager de Fortra"
slug: "multiples-vulnerabilidades-en-core-privileged-access-manager-de-fortra"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-02 00:00:00"
fecha_publicacion_iso: "2026-10-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Claves de acceso", "Desbordamiento", "Divulgación de información", "Inyección", "Vulnerabilidad"]
cve: ["CVE-2026-12627", "CVE-2026-79898", "CVE-2026-79901"]
territorio: "Internacional"
identificador: "INCIBE-2026-693"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-core-privileged-access-manager-de-fortra"
---


**INCIBE-CERT publicó el 2 de octubre de 2026 el aviso INCIBE-2026-693 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las siguientes versiones de Fortra Core Privileged Access Manager (BoKS):

rama 8.1: versiones 8.1.0.0 hasta 8.1.0.23;

rama 9.0: versiones 9.0.0.0 hasta 9.0.0.6.

La vulnerabilidad [CVE-2026-79901](https://www.cve.org/CVERecord?id=CVE-2026-79901) afecta únicamente a instalaciones que utilizan la gestión de archivos keytab de BoKS para administrar cuentas de servicio de Active Directory.

## Descripción

Fortra ha publicado 6 vulnerabilidades: 3 de severidad crítica, 2 de severidad alta y una de severidad media que, en caso de ser explotadas, podrían permitir provocar daños en la memoria, ejecutar comandos con privilegios de root, obtener credenciales de cuentas de servicio de Active Directory, acceder a información confidencial o provocar una denegación de servicio (DoS).

## Solución

Actualizar Fortra Core Privileged Access Manager (BoKS) a una de las siguientes versiones corregidas:

8.1.0.24 o posterior;

9.0.0.7 o posterior.

En las instalaciones que utilicen la gestión de archivos keytab, se recomienda cambiar las contraseñas de las cuentas de servicio afectadas después de instalar la actualización y comprobar que las nuevas claves se han distribuido correctamente.

Hasta completar la actualización, se recomienda restringir el acceso de red al servicio boks_autoregisterd, que utiliza el puerto 6507 de forma predeterminada.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-12627](https://www.cve.org/CVERecord?id=CVE-2026-12627) | Crítica | No | FORTRA |
| [CVE-2026-79898](https://www.cve.org/CVERecord?id=CVE-2026-79898) | Crítica | No | FORTRA |
| [CVE-2026-79901](https://www.cve.org/CVERecord?id=CVE-2026-79901) | Crítica | No | FORTRA |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-core-privileged-access-manager-de-fortra).
