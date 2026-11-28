---
titulo: "Múltiples vulnerabilidades en ScreenConnect y en la extensión RMM+"
slug: "multiples-vulnerabilidades-en-screenconnect-y-en-la-extension-rmm"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-16 00:00:00"
fecha_publicacion_iso: "2026-11-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Control de acceso", "Explotación", "Indicadores", "Intercambio de archivos", "Malware", "Remoto", "Software", "Vulnerabilidad"]
cve: ["CVE-2026-127063", "CVE-2026-84869"]
territorio: "Internacional"
identificador: "INCIBE-2026-897"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-screenconnect-y-en-la-extension-rmm"
---


**INCIBE-CERT publicó el 16 de noviembre de 2026 el aviso INCIBE-2026-897 de importancia crítica (5 sobre 5).**

## Recursos afectados

Clientes de ConnectWise ScreenConnect anteriores a la versión 26.6.5, tanto en instalaciones locales como en la nube.

Extensión RMM+ de DataComm para ScreenConnect. La ficha CVE incluye todas las versiones de la extensión. El riesgo se presenta si se conserva el secreto predeterminado de su API.

## Descripción

ConnectWise ha publicado 2 vulnerabilidades de severidad crítica asociadas a ScreenConnect, una en el cliente y otra en la extensión de terceros RMM+. Estas podrían permitir transferir y ejecutar archivos en determinadas sesiones o enviar comandos a los equipos gestionados.

## Solución

Actualizar cada cliente técnico de ScreenConnect a la versión 26.6.5 o posterior y comprobar la versión en cada equipo, también en despliegues en la nube. Consultar el boletín de actualización de ScreenConnect.

En instalaciones locales, desactivar inmediatamente Labtech Plus, RMM Plus, RMM+, RMM Plus Password Link y RMM+ Password Link. Mantenerlas desactivadas hasta que ConnectWise publique nuevas indicaciones. El fabricante también recomienda desactivar por precaución ITBoost Integration, RepairShopr Integration y Guest Session Starter.

Si se sospecha un compromiso, preservar los registros, revocar las sesiones activas desde un equipo de confianza e investigar con herramientas independientes de ScreenConnect. Consultar los indicadores de compromiso de ConnectWise.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-84869](https://www.cve.org/CVERecord?id=CVE-2026-84869) | Crítica | Si | CONNECTWISE |
| [CVE-2026-127063](https://www.cve.org/CVERecord?id=CVE-2026-127063) | Crítica | No | CONNECTWISE |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-screenconnect-y-en-la-extension-rmm).
