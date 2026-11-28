---
titulo: "Autenticación incorrecta en Cisco Catalyst SD-WAN Controller"
slug: "autenticacion-incorrecta-en-cisco-catalyst-sd-wan-controller"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-15 00:00:00"
fecha_publicacion_iso: "2026-05-15T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "Autenticación", "Cisco", "Comunicaciones y redes", "Escalada de privilegios", "Explotación", "Vulnerabilidad"]
cve: ["CVE-2026-20182"]
territorio: "Internacional"
identificador: "INCIBE-2026-353"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/autenticacion-incorrecta-en-cisco-catalyst-sd-wan-controller"
---


**INCIBE-CERT publicó el 15 de mayo de 2026 el aviso INCIBE-2026-353 de importancia crítica (5 sobre 5).**

## Recursos afectados

Los productos Cisco Catalyst SD-WAN Controller (anteriormente conocido como SD-WAN vSmart) y Cisco Catalyst SD-WAN Manager (anteriormente conocido como SD-WAN vManage), independientemente de la configuración del dispositivo y de su implementación:

On-Prem (instalación en local)

Cisco SD-WAN Cloud-Pro

Cisco SD-WAN Cloud (Cisco Managed)

Cisco SD-WAN for Government (FedRAMP)

Para un detalle más exhaustivo de las versiones afectadas, se recomienda consultar la tabla del enlace de CISCO de las referencias.

[Actualización 19/06/2026]

Cisco Catalyst SD-WAN: versiones anteriores a 20.9 (incluida), 20.9, 20.10, 20.11, 20.12, 20.13, 20.14, 20.15, 20.16, 20.18 y 26.1.

## Descripción

CISCO ha publicado un aviso donde informan de una vulnerabilidad de severidad crítica que, en caso de ser explotada, podría permitir a un atacante no autenticado y en remoto omitir la autenticación y obtener privilegios de administrador en el sistema afectado.

## Solución

Aplicar el parche que soluciona el problema. No hay ninguna medida de mitigación disponible, aparte de la instalación del parche.

Según la versión del producto, actualizar a alguna de las siguientes versiones:

versión 20.9: 20.9.9.1.

versión 20.10: 20.12.7.1.

versión 20.12: 20.12.5.4, 20.12.6.2 y 20.12.7.1.

versión 20.15: 20.15.4.4 y 20.15.5.2.

versión 20.18: 20.18.2.2.

versión 26.1:26.1.1.1.

Para los productos listados a continuación, es importante tener en cuenta que han alcanzado el final de su vida útil, por lo que se recomienda, principalmente, actualizar el producto a una versión con soporte:

versiones anteriores a la 20.9: se requiere migrar a una versión con soporte.

versión 20.11: 20.12.7.1.

versión 20.13: 20.15.5.2.

versión 20.14: 20.15.5.2.

versión 20.16: 20.18.2.2.

La vulnerabilidad también está resuelta en Cisco SD-WAN Cloud (Cisco Managed) Release 20.15.506 en la nube, pero en este caso, no es preciso que el usuario realice ninguna acción.

Para conocer la versión del producto se puede ver en la función "Ayuda" (Help) en la interfaz gráfica de usuario del servicio.

Debido a la severidad de esta vulnerabilidad y a que está siendo explotada, se recomienda actualizar lo antes posible.

Importante: Si se sospecha de que el sistema ha podido ser atacado, se recomienda lanzar el comando "request admin-tech" en cada uno de los componentes de control, en la implementación de SD-WAN antes de actualizar. De esta forma quedarán preservados los indicadores de compromiso (IoC). Después de que se haya recopilado el archivo admin-tech, actualizar el software cuanto antes.

[Actualización 19/06/2026]

Actualizar Cisco Catalyst SD-WAN a las siguientes versiones: 20.9: 20.9.9.1, 20.10: 20.12.7.1, 20.11: 20.12.7.1, 20.12: 20.12.5.4, 20.12.6.2 o 20.12.7.1, 20.13: 20.15.5.2, 20.14: 20.15.5.2, 20.15: 20.15.4.4 o 20.15.5.2, 20.16: 20.18.2.2, 20.18: 20.18.2.2, 26.1: 26.1.1.1

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-20182](https://www.cve.org/CVERecord?id=CVE-2026-20182) | Crítica | Si | CISCO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/autenticacion-incorrecta-en-cisco-catalyst-sd-wan-controller).
