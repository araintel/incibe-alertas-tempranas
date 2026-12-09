---
titulo: "Omisión de autenticación en TeamCity On-Premises de JetBrains"
slug: "omision-de-autenticacion-en-teamcity-on-premises-de-jetbrains"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Acceso no autorizado", "Actualización", "Autenticación", "Desarrollo SW", "Explotación", "Suplantación", "Vulnerabilidad"]
cve: ["CVE-2026-136858"]
territorio: "Internacional"
identificador: "INCIBE-2026-991"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-teamcity-premises-de-jetbrains"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-991 de importancia crítica (5 sobre 5).**

## Recursos afectados

TeamCity On-Premises en las ramas anteriores a 2026.1, en 2026.1 antes de 2026.1.7 y en 2026.2 antes de 2026.2.3. JetBrains ya ha protegido TeamCity Cloud. Sus clientes no tienen que intervenir.

## Descripción

Jiawei Guo ha informado sobre 1 vulnerabilidad de severidad crítica en el registro de agentes de TeamCity On-Premises. Un atacante sin autenticar con acceso al servidor por HTTP o HTTPS podría suplantar a un agente autorizado, interceptar compilaciones, obtener credenciales y alterar los archivos generados. watchTowr ha observado explotación activa.

## Solución

Actualizar el servidor a 2026.1.7, 2026.2.3, 2026.3 o una versión posterior.

Si no se puede actualizar, en versiones desde 2021.2 se puede instalar sin reiniciar el complemento de seguridad de JetBrains. Verificar que se ha aplicado incluso si está activada la instalación automática.

Revisar las conexiones de los agentes y las compilaciones inesperadas. Si se sospecha una intrusión, conservar registros y resultados, rotar las credenciales expuestas, comprobar los archivos generados y rastrear dónde se han distribuido.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-136858](https://www.cve.org/CVERecord?id=CVE-2026-136858) | Crítica | Sí | JETBRAINS |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-en-teamcity-premises-de-jetbrains).
