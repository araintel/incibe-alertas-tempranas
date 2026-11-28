---
titulo: "[Actualización 06/02/2026] Aplicación incorrecta de la integridad de los mensajes durante su transmisión en productos de Hitachi Energy"
slug: "actualizacion-06-02-2026-aplicacion-incorrecta-de-la-integridad-de-los-mensajes-durante-su-transmision-en-productos-de-hitachi-energy"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-02-06 00:00:00"
fecha_publicacion_iso: "2026-02-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Explotación de Vulnerabilidades de Configuración", "Vulnerabilidad"]
cve: ["CVE-2024-3596"]
territorio: "Internacional"
identificador: ""
importancia: ""
importancia_nivel: 0
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/aplicacion-incorrecta-de-la-integridad-de-los-mensajes-durante-su-transmision-en"
---


**INCIBE-CERT publicó el 6 de febrero de 2026 este aviso.**

## Recursos afectados

Todas las versiones de los productos:

AFS 660-B/C/S;

AFS 665-B/S;

AFS 670 v2.0;

AFS 650;

AFS 655;

AFS 670;

AFS 675;

AFS 677;

AFR 677;

AFF 660;

AFF 665.

[Actualización 06/02/2026]

Los siguientes productos también están afectados:

XMC20 versión R18;

XMC20 versión R17A y anteriores;

FOX61x versión R18;

FOX61x versión R17A y anteriores.

## Descripción

Hitachi Energy ha reportado 1 vulnerabilidad de severidad crítica que, en caso de ser explotada, permitiría a un atacante comprometer la integridad de los datos del producto afectado e interrumpir su disponibilidad.

## Solución

Se recomienda establecer la configuración de RADIUS en predeterminada, para habilitar la opción de autenticador de mensajes del servidor RADIUS.

Para obtener más información, consulte el aviso de seguridad de Hitachi Energy que se encuentra en los enlaces de las referencias.

[Actualización 06/02/2026]

Actualice los productos XMC20 versión R17A y FOX61x versión R17A a la versión R18.

En las versiones R18 de los productos, habilite la opción RADIUS Message-Authenticator en la configuración RADIUS del dispositivo y el servidor RADIUS.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2024-3596](https://www.cve.org/CVERecord?id=CVE-2024-3596) | Crítica | No | hitachienergy |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/aplicacion-incorrecta-de-la-integridad-de-los-mensajes-durante-su-transmision-en).
