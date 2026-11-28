---
titulo: "Múltiples vulnerabilidades en productos de Cisco"
slug: "multiples-vulnerabilidades-en-productos-de-cisco"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-15 00:00:00"
fecha_publicacion_iso: "2026-10-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Cisco", "Código arbitrario", "Denegación de servicio - DoS - DDoS", "Inyección", "Path Traversal", "RCE", "Vulnerabilidad", "XSS"]
cve: ["CVE-2026-20353", "CVE-2026-76440", "CVE-2026-76441", "CVE-2026-76443", "CVE-2026-76461", "CVE-2026-76519"]
territorio: "Internacional"
identificador: "INCIBE-2026-745"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-17"
---


**INCIBE-CERT publicó el 15 de octubre de 2026 el aviso INCIBE-2026-745 de importancia crítica (5 sobre 5).**

## Recursos afectados

Versiones 15.5 y anteriores, 16.0 y 16.5 de:

Cisco Secure Email Gateway, tanto en dispositivos físicos como virtuales;

Cisco Secure Email and Web Manager.

La vulnerabilidad [CVE-2026-76519](https://www.cve.org/CVERecord?id=CVE-2026-76519) afecta únicamente a Cisco Secure Email Gateway cuando el servicio File Reputation está habilitado y utiliza una versión de Content Scanner Tools anterior a la 25.3.0.5525.

## Descripción

Cisco ha publicado 6 vulnerabilidades: 5 de severidad crítica y una de severidad alta que, en caso de ser explotadas, podrían permitir a un atacante escribir archivos arbitrarios, ejecutar comandos con privilegios de root, eludir controles de acceso, realizar ataques de Path Traversal, ejecutar inyecciones de comandos, código o SQL, provocar Cross-Site Scripting (XSS) o causar una denegación de servicio (DoS).

Cisco ha confirmado la explotación activa de [CVE-2026-76519](https://www.cve.org/CVERecord?id=CVE-2026-76519). El boletín de endurecimiento también indica que una vulnerabilidad perteneciente a la clase de neutralización incorrecta está siendo explotada activamente y remite al aviso específico de [CVE-2026-76461](https://www.cve.org/CVERecord?id=CVE-2026-76461).

## Solución

Actualizar los productos afectados a las siguientes versiones:

Cisco Secure Email Gateway 15.5 y anteriores: 15.5.5-014;

Cisco Secure Email Gateway 16.0: migrar a una versión corregida;

Cisco Secure Email Gateway 16.5: 16.5.0-780;

Cisco Secure Email and Web Manager 15.5 y anteriores: 15.5.5-006;

Cisco Secure Email and Web Manager 16.0: migrar a una versión corregida;

Cisco Secure Email and Web Manager 16.5: 16.5.0-429.

Para corregir [CVE-2026-76519](https://www.cve.org/CVERecord?id=CVE-2026-76519) también puede actualizarse Content Scanner Tools a la versión 25.3.0.5525 o posterior. Esta actualización no requiere reiniciar el producto. Los clientes que tengan habilitadas las actualizaciones automáticas no necesitan realizar ninguna acción una vez aplicado el paquete.

No existen soluciones alternativas que corrijan estas vulnerabilidades.

Si se sospecha que un dispositivo ha sido comprometido, Cisco recomienda conservar la información forense antes de actualizarlo. En dispositivos virtuales se aconseja desplegar una nueva máquina con una versión corregida, reconstruir la configuración sin importar archivos anteriores y renovar las credenciales y el material criptográfico.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-76519](https://www.cve.org/CVERecord?id=CVE-2026-76519) | Crítica | Sí | CISCO |
| [CVE-2026-76440](https://www.cve.org/CVERecord?id=CVE-2026-76440) | Crítica | No | CISCO |
| [CVE-2026-76441](https://www.cve.org/CVERecord?id=CVE-2026-76441) | Crítica | No | CISCO |
| [CVE-2026-20353](https://www.cve.org/CVERecord?id=CVE-2026-20353) | Crítica | No | CISCO |
| [CVE-2026-76443](https://www.cve.org/CVERecord?id=CVE-2026-76443) | Crítica | No | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-cisco-17).
