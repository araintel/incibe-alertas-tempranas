---
titulo: "Múltiples vulnerabilidades en productos de Ivanti"
slug: "multiples-vulnerabilidades-en-productos-de-ivanti"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Código arbitrario", "Inyección", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-126124", "CVE-2026-141275"]
territorio: "Internacional"
identificador: "INCIBE-2026-997"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-6"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-997 de importancia crítica (5 sobre 5).**

## Recursos afectados

Ivanti IT Service Management anterior a 2026.3.1.3.

Ivanti IT Service Management en instalaciones locales de las ramas 2025.3, 2025.4, 2026.1 y 2026.2 sin el parche de seguridad de noviembre de 2026.

Ivanti Virtual Traffic Manager anterior a 22.9R7.

## Descripción

Ivanti ha publicado 6 vulnerabilidades, 2 de severidad crítica y 4 altas, en IT Service Management y Virtual Traffic Manager. Un atacante sin autenticar podría ejecutar código o acceder a la administración de la aplicación. Otros fallos permitirían a usuarios autenticados ejecutar consultas SQL u órdenes del sistema.

## Solución

Comprobar que IT Service Management esté en 2026.3.1.3 o posterior. En despliegues locales, aplicar el parche de noviembre de 2026 de la rama instalada, según el boletín de IT Service Management.

Actualizar Virtual Traffic Manager a 22.9R7 o posterior y verificar la versión de cada instancia.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-126124](https://www.cve.org/CVERecord?id=CVE-2026-126124) | Crítica | No | IVANTI |
| [CVE-2026-141275](https://www.cve.org/CVERecord?id=CVE-2026-141275) | Crítica | No | IVANTI |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-ivanti-6).
