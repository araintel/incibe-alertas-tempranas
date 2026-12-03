---
titulo: "Credenciales embebidas en los medidores SevenExcellence de METTLER TOLEDO"
slug: "credenciales-embebidas-en-los-medidores-sevenexcellence-de-mettler-toledo"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-02 00:00:00"
fecha_publicacion_iso: "2026-12-02T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Configuración", "Contraseña", "Integridad", "Remoto", "Vulnerabilidad"]
cve: ["CVE-2026-129107"]
territorio: "Internacional"
identificador: "INCIBE-2026-967"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/credenciales-embebidas-en-los-medidores-sevenexcellence-de-mettler-toledo"
---


**INCIBE-CERT publicó el 2 de diciembre de 2026 el aviso INCIBE-2026-967 de importancia crítica (5 sobre 5).**

## Recursos afectados

Medidores SevenExcellence S400, S470, S475, S479, S500, S700, S900 y S975 con firmware desde 2.2.1 hasta 4.3.7, ambas versiones incluidas. En la versión 4.3.7, la cuenta de control remoto está desactivada de forma predeterminada cuando el medidor funciona en modo autónomo.

## Descripción

METTLER TOLEDO, en colaboración con CERT@VDE, ha informado sobre 1 vulnerabilidad de severidad crítica en los medidores de pH SevenExcellence. Un atacante remoto sin autenticar que obtuviera las credenciales de una cuenta incorporada en el equipo podría acceder como administrador y modificar la configuración o los parámetros de calibración. Esto podría producir mediciones incorrectas.

## Solución

Actualizar el firmware a la versión 4.3.7 desde una fuente oficial y mantener desactivado el control remoto cuando no sea necesario. Esta versión mitiga el fallo en modo autónomo. Si un administrador vuelve a activar el control remoto, la cuenta vuelve a quedar disponible.

Restringir el acceso al medidor a una red de gestión de confianza mediante reglas de cortafuegos, listas de control de acceso o una VPN. Evitar la exposición directa a Internet. Consultar las medidas del fabricante.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-129107](https://www.cve.org/CVERecord?id=CVE-2026-129107) | Crítica | No | METTLER TOLEDO |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/credenciales-embebidas-en-los-medidores-sevenexcellence-de-mettler-toledo).
