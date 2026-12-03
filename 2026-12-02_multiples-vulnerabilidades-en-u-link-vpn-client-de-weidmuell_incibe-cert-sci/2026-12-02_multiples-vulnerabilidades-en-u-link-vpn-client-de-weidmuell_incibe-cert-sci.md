---
titulo: "Múltiples vulnerabilidades en u-link VPN-Client de Weidmueller"
slug: "multiples-vulnerabilidades-en-u-link-vpn-client-de-weidmueller"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Inyección", "Redes", "Sistemas de control industrial", "VPN", "Vulnerabilidad"]
cve: ["CVE-2026-108043", "CVE-2026-108044", "CVE-2026-108045"]
territorio: "Internacional"
identificador: "INCIBE-2026-969"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-u-link-vpn-client-de-weidmueller"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-969 de importancia crítica (5 sobre 5).**

## Recursos afectados

u-link VPN-Client para Windows desde 2.0.0 incluida hasta 3.0.31 excluida, distribuido con las siguientes referencias:

U-LINK-50-DEVICES-1Y (2870090000), U-LINK-100-DEVICES-1Y (2870100000), U-LINK-250-DEVICES-1Y (2870110000) y U-LINK-500-DEVICES-1Y (2870120000).

U-LINK-1-CONNECTION-1Y (2870130000), U-LINK-CNSERVER-1Y (2870140000), U-LINK-1000-DEVICES-1Y (2924220000) y U-LINK-BASIC-EXTENSION-1Y (3024610000).

## Descripción

Weidmueller, en colaboración con CERT@VDE, ha informado sobre 3 vulnerabilidades comunicadas por AWCP en u-link VPN-Client: 2 de severidad crítica y 1 alta. Un atacante remoto podría redirigir el tráfico del equipo o, si controlara las respuestas del servidor VPN, ejecutar código con los permisos del usuario conectado. En la rama 2.x, un usuario local con privilegios bajos también podría alterar las rutas de red.

## Solución

Actualizar u-link VPN-Client a la versión 3.0.31 o posterior en cada equipo Windows que tenga instalado el cliente. Los equipos con la rama 2.x también deben pasar a la versión corregida. El fabricante identifica el instalador como u-link_VPN-Client_Setup en su boletín de seguridad.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-108044](https://www.cve.org/CVERecord?id=CVE-2026-108044) | Crítica | No | WEIDMUELLER |
| [CVE-2026-108043](https://www.cve.org/CVERecord?id=CVE-2026-108043) | Crítica | No | WEIDMUELLER |
| [CVE-2026-108045](https://www.cve.org/CVERecord?id=CVE-2026-108045) | Alta | No | WEIDMUELLER |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-u-link-vpn-client-de-weidmueller).
