---
titulo: "[Actualización 17/12/2026] Múltiples vulnerabilidades en productos de Fortinet"
slug: "actualizacion-17-12-2026-multiples-vulnerabilidades-en-productos-de-fortinet"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-17 00:00:00"
fecha_publicacion_iso: "2026-12-17T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Cloud", "Código arbitrario", "Comunicaciones y redes", "Contraseña", "Control de acceso", "Cortafuego", "Explotación", "Gestión de identidades", "Path Traversal", "RCE", "Vulnerabilidad", "Web"]
cve: ["CVE-2026-142383", "CVE-2026-147577", "CVE-2026-149137", "CVE-2026-149138"]
territorio: "Internacional"
identificador: "INCIBE-2026-1007"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-5"
---


**INCIBE-CERT publicó el 17 de diciembre de 2026 el aviso INCIBE-2026-1007 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los intervalos indicados incluyen las versiones inicial y final.

FortiAuthenticator ([CVE-2026-149138](https://www.cve.org/CVERecord?id=CVE-2026-149138)). Versiones 8.0.0 a 8.0.4 y 6.6.0 a 6.6.11.

FortiWeb ([CVE-2026-142383](https://www.cve.org/CVERecord?id=CVE-2026-142383)). Versiones 8.0.2 a 8.0.5, 7.6.5 a 7.6.9, 7.4.10 a 7.4.12 y 7.2.12.

FortiManager y FortiAnalyzer ([CVE-2026-149137](https://www.cve.org/CVERecord?id=CVE-2026-149137)). Versiones 8.0.0 a 8.0.1, 7.6.0 a 7.6.7, 7.4.0 a 7.4.11 y 7.2.0 a 7.2.12.

FortiManager Cloud y FortiAnalyzer Cloud ([CVE-2026-149137](https://www.cve.org/CVERecord?id=CVE-2026-149137)). Versiones 8.0.1, 7.6.0 a 7.6.7, 7.4.1 a 7.4.11 y 7.2.1 a 7.2.12.

FortiManager, FortiAnalyzer, FortiManager Cloud y FortiAnalyzer Cloud ([CVE-2026-147577](https://www.cve.org/CVERecord?id=CVE-2026-147577)). Versiones 8.0.1, 8.0.2 y 7.6.8.

## Descripción

Gwendal Guegniaud, Loic Pantano y Theo Leleu, del equipo de seguridad de productos de Fortinet, han informado sobre 4 vulnerabilidades de severidad crítica. Un atacante remoto sin autenticar podría acceder a cuentas de usuario en FortiAuthenticator, realizar operaciones como administrador en FortiWeb o ejecutar código o comandos arbitrarios en FortiManager, FortiAnalyzer y sus ediciones en la nube.

Fortinet ha confirmado la explotación activa de [CVE-2026-147577](https://www.cve.org/CVERecord?id=CVE-2026-147577) en FortiManager. El fabricante no ha comunicado explotación de este fallo en FortiAnalyzer ni en las ediciones en la nube.

## Solución

Priorizar FortiManager y revisar los indicadores de compromiso de FG-IR-26-290. Fortinet recomienda comprobar si existe el archivo /tmp/a_auth_keys.bak con el comando diagnose system filesystem list tmp y contrastar los registros con las direcciones IP del boletín.

Actualizar a las siguientes versiones o a otras posteriores de la misma rama. En los servicios en la nube, comprobar que se haya aplicado la corrección.

FortiManager y FortiAnalyzer, incluidas sus ediciones Cloud. Instalar 8.0.3, 7.6.9, 7.4.12 o 7.2.13, según la rama.

FortiAuthenticator. Instalar 8.0.5 o 6.6.12.

FortiWeb. Instalar 8.0.6, 7.6.10, 7.4.14 o 7.2.13.

Las versiones 8.0.2 y 7.6.8 de FortiManager y FortiAnalyzer corrigen [CVE-2026-149137](https://www.cve.org/CVERecord?id=CVE-2026-149137), pero siguen afectadas por [CVE-2026-147577](https://www.cve.org/CVERecord?id=CVE-2026-147577). Para cubrir ambos fallos en esas ramas es necesario instalar al menos 8.0.3 o 7.6.9, respectivamente.

Si no es posible actualizar FortiManager de inmediato, Fortinet propone limitar el acceso de administración a las direcciones IP autorizadas mediante políticas local-in, definir equipos de confianza para todas las cuentas de administración sin excepción o deshabilitar el acceso administrativo por HTTP y HTTPS. Estas medidas temporales se aplican a [CVE-2026-147577](https://www.cve.org/CVERecord?id=CVE-2026-147577).

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-147577](https://www.cve.org/CVERecord?id=CVE-2026-147577) | Crítica | Sí | FORTINET |
| [CVE-2026-149138](https://www.cve.org/CVERecord?id=CVE-2026-149138) | Crítica | No | FORTINET |
| [CVE-2026-142383](https://www.cve.org/CVERecord?id=CVE-2026-142383) | Crítica | No | FORTINET |
| [CVE-2026-149137](https://www.cve.org/CVERecord?id=CVE-2026-149137) | Crítica | No | FORTINET |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-fortinet-5).
