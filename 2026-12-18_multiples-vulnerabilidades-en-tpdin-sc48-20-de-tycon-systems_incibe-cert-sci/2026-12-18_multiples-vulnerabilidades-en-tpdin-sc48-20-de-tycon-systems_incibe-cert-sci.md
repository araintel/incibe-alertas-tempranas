---
titulo: "Múltiples vulnerabilidades en TPDIN-SC48-20 de Tycon Systems"
slug: "multiples-vulnerabilidades-en-tpdin-sc48-20-de-tycon-systems"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-18 00:00:00"
fecha_publicacion_iso: "2026-12-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Certificado", "Código arbitrario", "Contraseña", "Control de acceso", "Copia seguridad - backup", "Denegación de servicio - DoS - DDoS", "Dispositivo", "Divulgación de información", "Sistemas de control industrial", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-149932", "CVE-2026-149933", "CVE-2026-149934", "CVE-2026-149935", "CVE-2026-149936", "CVE-2026-149937"]
territorio: "Internacional"
identificador: "INCIBE-2026-1045"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-tpdin-sc48-20-de-tycon-systems"
---


**INCIBE-CERT publicó el 18 de diciembre de 2026 el aviso INCIBE-2026-1045 de importancia crítica (5 sobre 5).**

## Recursos afectados

TPDIN-SC48-20 V3 con firmware de la placa de conmutación anterior a 3.2.0. En el caso de [CVE-2026-149937](https://www.cve.org/CVERecord?id=CVE-2026-149937), el intervalo se limita a las versiones 3.0.8 a 3.1.1, ambas incluidas. La placa del regulador de carga MPPT dispone de un firmware independiente.

## Descripción

Abdiwelli Guled y Tycon Systems han informado a CISA sobre 6 vulnerabilidades en TPDIN-SC48-20 V3, 4 de severidad crítica y 2 altas. Su explotación podría permitir a un atacante controlar los relés y la alimentación de los puertos, obtener credenciales, interumpir el servicio o ejecutar código arbitrario.

## Solución

Actualizar la placa de conmutación a 3.2.0 o posterior desde la página de descargas de Tycon Systems. Las notas de la versión 3.2.1 permiten realizar la actualización directa.

Desde 3.1.1 o anterior, instalar TPDIN-SC48-20-V3_v3.2.1.hex en la página Update.

Desde 3.2.0, instalar TPDIN-SC48-20-V3_v3.2.1.tfw o aceptar la actualización que ofrece el equipo.

Tras el reinicio, comprobar la versión, crear la cuenta de administración si el sistema lo solicita y volver a guardar las contraseñas desde Network.

Guardar una nueva copia de la configuración desde System. Las copias anteriores a 3.2.0 son incompatibles con el nuevo formato cifrado.

Deshabilitar Telnet y SNMP si no son necesarios. Si se utilizan, sustituir la contraseña de Telnet y las cadenas de comunidad SNMP por valores únicos. Repetir esta comprobación tras restablecer los valores de fábrica.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-149932](https://www.cve.org/CVERecord?id=CVE-2026-149932) | Crítica | No | TYCON SYSTEMS |
| [CVE-2026-149933](https://www.cve.org/CVERecord?id=CVE-2026-149933) | Crítica | No | TYCON SYSTEMS |
| [CVE-2026-149934](https://www.cve.org/CVERecord?id=CVE-2026-149934) | Crítica | No | TYCON SYSTEMS |
| [CVE-2026-149936](https://www.cve.org/CVERecord?id=CVE-2026-149936) | Crítica | No | TYCON SYSTEMS |
| [CVE-2026-149935](https://www.cve.org/CVERecord?id=CVE-2026-149935) | Alta | No | TYCON SYSTEMS |
| [CVE-2026-149937](https://www.cve.org/CVERecord?id=CVE-2026-149937) | Alta | No | TYCON SYSTEMS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-tpdin-sc48-20-de-tycon-systems).
