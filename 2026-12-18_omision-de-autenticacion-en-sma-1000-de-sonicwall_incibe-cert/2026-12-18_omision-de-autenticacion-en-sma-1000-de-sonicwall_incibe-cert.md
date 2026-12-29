---
titulo: "[Actualización 29/12/2026] Omisión de autenticación en SMA 1000 de SonicWall"
slug: "actualizacion-29-12-2026-omision-de-autenticacion-en-sma-1000-de-sonicwall"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-29 00:00:00"
fecha_publicacion_iso: "2026-12-29T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Comunicaciones y redes", "Configuración", "Control de acceso", "Dispositivo", "Divulgación de información", "Indicadores", "Remoto", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-152654"]
territorio: "Internacional"
identificador: "INCIBE-2026-1047"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-sma-1000-de-sonicwall"
---


**INCIBE-CERT publicó el 29 de diciembre de 2026 el aviso INCIBE-2026-1047 de importancia crítica (5 sobre 5).**

## Recursos afectados

SonicWall SMA 1000, modelos 6210, 7210 y 8200v, este último en todos los hipervisores, con firmware 12.4.3-03670 o anterior. La versión 12.5.0 no está afectada.

## Descripción

Vlad Stolyarov, de Anthropic, ha informado sobre 1 vulnerabilidad de severidad crítica en la API de administración de SonicWall Secure Mobile Access (SMA) 1000. Un atacante remoto sin autenticar que pudiera acceder a la interfaz de gestión podría leer la configuración y modificar parámetros de seguridad. Si también tuviera acceso a SSH, podría tomar el control del sistema operativo.

SonicWall ha recibido informaciones sobre una posible explotación de la vulnerabilidad, aunque no ha confirmado ataques contra los equipos de sus clientes.

## Solución

Actualizar el firmware de los equipos afectados a la versión 12.4.3-04052 siguiendo el aviso de SonicWall. El fabricante recomienda además las siguientes medidas.

Permitir el acceso a la interfaz de gestión del puerto TCP 8443 solo desde redes administrativas de confianza. Aplicar las restricciones en un cortafuegos externo y evitar la exposición a Internet.

Bloquear las conexiones SSH entrantes al puerto TCP 22 desde el cortafuegos externo. Si se necesitan, permitir únicamente las direcciones IP de los administradores autorizados.

Revisar los registros locales y centralizados en busca de accesos a la API sin inicio de sesión, exportaciones imprevistas de la configuración, claves SSH desconocidas o cambios no autorizados en cuentas, tareas o servicios de inicio.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-152654](https://www.cve.org/CVERecord?id=CVE-2026-152654) | Crítica | No | SONICWALL |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-sma-1000-de-sonicwall).
