---
titulo: "Múltiples vulnerabilidades en productos de Innovar Healthcare"
slug: "multiples-vulnerabilidades-en-productos-de-innovar-healthcare"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Contraseña", "Sector sanitario - salud", "Sistemas de control industrial", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-128050", "CVE-2026-128061"]
territorio: "Internacional"
identificador: "INCIBE-2026-970"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-innovar-healthcare"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-970 de importancia crítica (5 sobre 5).**

## Recursos afectados

Innovar Healthcare BridgeLink anterior a 26.3.1.

NextGen Healthcare Mirth Connect anterior a 4.7.0 para el fallo crítico. Se incluye hasta 4.7.1 para los fallos relativos al almacén de claves y a la política de contraseñas. En Mirth Connect, la afectación del almacén de claves se limita a la imagen oficial de Docker.

Open Integration Engine 4.6.0 y anteriores para los fallos relativos a la cuenta administrativa predeterminada y a la política de contraseñas.

## Descripción

Jeroen van der Ham-de Vos y Gus Verbeek han informado sobre 3 vulnerabilidades en plataformas de integración sanitaria: 1 de severidad crítica, 1 alta y 1 media. Si una instalación conserva credenciales predeterminadas y expone la interfaz de administración, un atacante podría ejecutar código en el servidor. Los demás fallos podrían facilitar la obtención de credenciales, la suplantación del servidor o el acceso mediante contraseñas débiles.

## Solución

BridgeLink: actualizar a la versión 26.3.1 o posterior.

Open Integration Engine: actualizar a la versión 4.6.1 o posterior.

Mirth Connect: la versión 4.7.0 desactiva de forma predeterminada los scripts de los canales. En instalaciones Docker, obtener la imagen oficial actualizada del portal de NextGen Healthcare y establecer credenciales propias para el almacén de claves.

En las instalaciones existentes, cambiar las credenciales administrativas predeterminadas, limitar el acceso de red a la API de administración y comprobar la política de contraseñas en mirth.properties. Estos ajustes son especialmente importantes cuando no sea posible actualizar de inmediato.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-128050](https://www.cve.org/CVERecord?id=CVE-2026-128050) | Crítica | No | INNOVAR HEALTHCARE |
| [CVE-2026-128061](https://www.cve.org/CVERecord?id=CVE-2026-128061) | Alta | No | INNOVAR HEALTHCARE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-innovar-healthcare).
