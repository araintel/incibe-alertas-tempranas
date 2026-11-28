---
titulo: "Múltiples vulnerabilidades en productos de Ivanti"
slug: "multiples-vulnerabilidades-en-productos-de-ivanti"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-10-14 00:00:00"
fecha_publicacion_iso: "2026-10-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Acceso no autorizado", "Actualización", "Código arbitrario", "Divulgación de información", "Explotación", "Path Traversal", "RCE", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-104935", "CVE-2026-106042", "CVE-2026-109412"]
territorio: "Internacional"
identificador: "INCIBE-2026-737"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-4"
---


**INCIBE-CERT publicó el 14 de octubre de 2026 el aviso INCIBE-2026-737 de importancia alta (4 sobre 5).**

## Recursos afectados

Ivanti Connect Secure:25.1.1.1 y anteriores;

25.1.2.2 y anteriores;

22.8R2.4 y anteriores de la rama 22.8.X.

Ivanti Xtraction, versiones 2026.2.1 y anteriores.

Ivanti Neurons Patch for Intune, entornos en la nube anteriores a la actualización automática aplicada el 16 de septiembre de 2026.

Las versiones 22.7R2.14 y anteriores de Ivanti Connect Secure no están afectadas por [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935).

## Descripción

Ivanti ha publicado 7 vulnerabilidades: 2 de severidad crítica, 3 de severidad alta y 2 de severidad...

## Solución

Aplicar las siguientes actualizaciones:

Ivanti Connect Secure 25.1.1.1 y anteriores: actualizar a la versión 25.1.1.2;

Ivanti Connect Secure 25.1.2.2 y anteriores: actualizar a la versión 25.1.3.0, 25.1.3.1 o posterior;

Ivanti Connect Secure 22.8R2.4 y anteriores: actualizar a la versión 22.8R2.5. Ivanti recomienda migrar posteriormente a la rama 25.1;

Ivanti Xtraction 2026.2.1 y anteriores: actualizar a la versión 2026.4.

La corrección para Ivanti Neurons Patch for Intune fue aplicada automáticamente en todos los entornos en la nube el 16 de septiembre de 2026. Como medida preventiva, Ivanti recomienda rotar el secreto de cliente asociado al registro de la aplicación de Microsoft Entra ID utilizado por Patch for Intune Application Publisher.

Para Ivanti Connect Secure, se recomienda ejecutar regularmente la herramienta Integrity Checker Tool y revisar los indicadores de compromiso publicados por Volexity. Antes de actualizar un dispositivo sospechoso, deben preservarse los registros, las copias de configuración y las imágenes del sistema necesarias para una posible investigación.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-104935](https://www.cve.org/CVERecord?id=CVE-2026-104935) | Alta | Si | IVANTI |
| [CVE-2026-106042](https://www.cve.org/CVERecord?id=CVE-2026-106042) | Crítica | No | IVANTI |
| [CVE-2026-109412](https://www.cve.org/CVERecord?id=CVE-2026-109412) | Crítica | No | IVANTI |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-4).
