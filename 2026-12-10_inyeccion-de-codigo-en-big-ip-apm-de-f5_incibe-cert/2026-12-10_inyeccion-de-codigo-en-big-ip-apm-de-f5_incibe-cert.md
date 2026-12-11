---
titulo: "Inyección de código en BIG-IP APM de F5"
slug: "inyeccion-de-codigo-en-big-ip-apm-de-f5"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-10 00:00:00"
fecha_publicacion_iso: "2026-12-10T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Comunicaciones y redes", "Control de acceso", "Explotación", "Inyección", "RCE", "Virtualización", "Vulnerabilidad"]
cve: ["CVE-2026-145717"]
territorio: "Internacional"
identificador: "INCIBE-2026-1005"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-big-ip-apm-de-f5"
---


**INCIBE-CERT publicó el 10 de diciembre de 2026 el aviso INCIBE-2026-1005 de importancia crítica (5 sobre 5).**

## Recursos afectados

La vulnerabilidad afecta a las siguientes versiones de BIG-IP cuando APM está habilitado y se ha configurado un perfil VDI.

21.1.0.

Desde 17.5.0 hasta 17.5.1, ambas incluidas.

Desde 17.1.0 hasta 17.1.3, ambas incluidas.

## Descripción

Magnus Stubman, de Mandiant, ha informado a F5 sobre 1 vulnerabilidad de severidad crítica en BIG-IP Access Policy Manager (APM). Un atacante remoto sin autenticar podría ejecutar código arbitrario en el componente que procesa el tráfico si el módulo APM está habilitado y se ha configurado un perfil de infraestructura de escritorio virtual (VDI). F5 ha confirmado la explotación activa de esta vulnerabilidad.

## Solución

Identificar la versión base y el parche de ingeniería instalado. Seleccionar la compilación correspondiente según la guía K000164487 y descargarla desde MyF5. Si se utiliza una compilación personalizada, solicitar un parche específico al soporte de F5.

Rama 21.1. Instalar Hotfix-BIGIP-21.1.0.4.0.48.3-ENG.iso.

Rama 17.5. Para versiones base hasta 17.5.1.11 o el parche 17.5.1.11.0.61.12, instalar Hotfix-BIGIP-17.5.1.11.0.177.12-ENG.iso. Si ya se utiliza 17.5.1.10.0.7.35, 17.5.1.10.0.37.35 o 17.5.1.10.0.80.35, instalar Hotfix-BIGIP-17.5.1.10.0.104.35-ENG.iso.

Rama 17.1. Para versiones base hasta 17.1.3.7 o el parche 17.1.3.7.0.21.4, instalar Hotfix-BIGIP-17.1.3.7.0.57.4-ENG.iso. Si ya se utiliza 17.1.3.6.0.9.20 o 17.1.3.6.0.14.20, instalar Hotfix-BIGIP-17.1.3.6.0.17.20-ENG.iso.

Si no es posible actualizar de inmediato, solicitar al soporte de F5 una regla iRule de mitigación.

Revisar los indicadores de compromiso publicados por F5. Comprobar la integridad de los archivos de arranque, en particular los de /etc/bigstart/scripts/, y contrastar los cambios con la actividad de iControl y los registros de tráfico. La ausencia de estos indicios no descarta que el equipo se haya visto comprometido.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-145717](https://www.cve.org/CVERecord?id=CVE-2026-145717) | Crítica | Sí | F5 |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-big-ip-apm-de-f5).
