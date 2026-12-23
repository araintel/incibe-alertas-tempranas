---
titulo: "Múltiples vulnerabilidades en productos de Beckhoff"
slug: "multiples-vulnerabilidades-en-productos-de-beckhoff"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-23 00:00:00"
fecha_publicacion_iso: "2026-12-23T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Acceso no autorizado", "Actualización", "Ataque de Fuerza Bruta", "Autenticación", "Código arbitrario", "Contraseña", "Control de acceso", "Divulgación de información", "HMI", "Inyección", "Microsoft", "RCE", "Remoto", "Sistemas de control industrial", "Sistemas embebidos", "Vulnerabilidad", "Windows"]
cve: ["CVE-2026-105519", "CVE-2026-142748", "CVE-2026-145705", "CVE-2026-93557"]
territorio: "Internacional"
identificador: "INCIBE-2026-1063"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-beckhoff-1"
---


**INCIBE-CERT publicó el 23 de diciembre de 2026 el aviso INCIBE-2026-1063 de importancia crítica (5 sobre 5).**

## Recursos afectados

Beckhoff Device Manager UI en equipos IPC y CX ([CVE-2026-93557](https://www.cve.org/CVERecord?id=CVE-2026-93557)). Versiones afectadas de las imágenes de sistema operativo, con ambos extremos incluidos:

Windows CE 6.0 con TwinCAT 3.1, compilación 4024 (CX50x0, CBxx53, CB3052 y CB3054): de v400a a v410c.

Windows Embedded Compact 7 con TwinCAT 3.1, compilación 4024 (CX20x0, CBxx55, CBxx56, CX51x0, CBxx63, CX9020, CB3011, CX81xx y CX8191): de v600a a v610c.

Windows CE 6.0 con TwinCAT 2.11 R3 (CB3052, CB3054, CX50x0, CBxx53 y CX80xx): de v100a a v356o. En CX8091, de v100a a v353g.

Windows Embedded Compact 7 con TwinCAT 2.11 R3 (CX20x0, CBxx55, CBxx56, CX51x0, CBxx63, CX9020 y CB3011): de v100a a v504o.

Imágenes con Windows 10 afectadas por el fallo de autenticación:

CX (CX1800-0591-0009, CX1800-0591-0011, CX1800-0991-1011, CX1800-0991-1013, CX1800-0991-1015, CX1800-0991-1017 y CX1800-0991-1021): hasta la versión 2026-00-0005P, incluida.

CX (CX1800-0591-1009, CX1800-0591-1011, CX1800-0591-1013, CX1800-0791-0011, CX1800-0791-0017, CX1800-0791-0021, CX1800-0791-1011, CX1800-0791-1013, CX1800-0791-1017, CX1800-0791-1021, CX1800-1191-1013, CX1800-1191-1017 y CX1800-1191-1021): hasta la versión 2026-00-0005P, incluida.

CX (CX1800-0791-1015 y CX1800-1191-1019): hasta la versión 2026-00-0005S, incluida.

CX (CX1800-0991-1019): hasta la versión 2026-00-0005S, incluida.

IPC (IN-0406-0102-01-0, IN-0406-0102-02-0, IN-0406-0102-03-0 y IN-0406-0102-04-0): hasta la versión 2026-01-0005O, incluida.

IPC (IN-0406-0112-01-0, IN-0406-0112-02-0, IN-0406-0112-02-1, IN-0406-0112-03-0, IN-0406-0112-03-1, IN-0406-0112-04-0, IN-0409-0502-01-0, IN-0409-0502-02-0, IN-0409-0512-01-0, IN-0409-0512-01-1, IN-0409-0512-02-0, IN-0409-0512-02-1, IN-0409-0512-05-1, IN-0409-0512-06-1, IN-0409-0512-07-1, IN-1211-0712-06-1, IN-1211-0712-07-1, IN-1211-0712-09-1, IN-1211-0712-13-1, IN-1211-0712-14-1 y IN-1211-0712-16-1): hasta la versión 2026-00-0005O, incluida.

IPC (IN-0410-0612-01-0, IN-0410-0612-01-1, IN-0410-0612-02-0, IN-0410-0612-02-1, IN-0410-0612-05-1,…

## Descripción

Daniel Kim ha informado sobre 1 vulnerabilidad en Beckhoff Device Manager UI, en coordinación con CISA. Beckhoff ha publicado además un boletín sobre 3 fallos de componentes de Microsoft utilizados en sus equipos. En total, los 2 boletines recogen 4 vulnerabilidades, 2 de severidad crítica y 2 altas.

Un atacante remoto podría acceder a una cuenta de administrador mediante un ataque de fuerza bruta. Los fallos de Microsoft podrían permitirle ejecutar código o acceder a información sensible. Si lograra controlar el equipo, podría detener o modificar la aplicación que gobierna el proceso industrial.

## Solución

Consultar el nombre y la versión de la imagen en la pantalla de inicio de Beckhoff Device Manager UI. En Windows, comprobar también la compilación con winver y las actualizaciones de .NET Framework instaladas. Aplicar los parches de Microsoft no cambia el identificador de la imagen de Beckhoff.

Para Beckhoff Device Manager UI, instalar la primera imagen corregida que corresponda al equipo o una posterior, según el boletín 2026-002:

Windows CE 6.0: v410d con TwinCAT 3.1 o v356p con TwinCAT 2.11 R3.

Windows Embedded Compact 7: v610d con TwinCAT 3.1 o v504p con TwinCAT 2.11 R3.

Windows 10 en CX: 2026-22-0005W para CX1800-0591-0009, CX1800-0591-0011 y las referencias CX1800-0991 indicadas. Para las demás referencias CX afectadas, 2026-21-0005W.

Windows 10 en IPC: 2026-22-0005V para las referencias afectadas de IN-0406-0102 e IN-0410-0612. Para las de IN-0406-0112, IN-0409 e IN-1211, 2026-21-0005V.

En instalaciones existentes con Windows 10, Beckhoff ofrece también un script para limitar los intentos de inicio de sesión. Verificar los requisitos y la integridad del archivo según el primer boletín. La política afecta también al acceso local y puede bloquear temporalmente al administrador.

Para los fallos de Microsoft, instalar la imagen 2026-31-0063A o posterior en los equipos afectados con Windows 10 LTSC 2019 o 2021 y Windows 11 LTSC 2024. Las imágenes se solicitan al servicio técnico de Beckhoff. Para Windows 10 LTSB 2016 no hay imagen corregida y se necesita una licencia de actualizaciones de seguridad extendidas (ESU) por equipo.

Antes de aplicar los parches de Microsoft en imágenes de Beckhoff con Windows 11, revisar la incompatibilidad con la API de la BIOS (BAPI). Seguir las precauciones sobre la integridad de código protegida por hipervisor (HVCI) y el reinicio indicadas en el boletín 2026-003.

Para actualizar las instalaciones existentes, aplicar el paquete de .NET Framework correspondiente a la versión instalada y la actualización de Windows indicada para HTTP.sys e IIS, o las que las sustituyan:

Windows 11 IoT Enterprise LTSC 2024: KB5137282 y KB5143579 (compilación 26100.10251).

Windows 10 IoT Enterprise LTSC 2021: KB5139806 y KB5143583 (compilación 19044…

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-93557](https://www.cve.org/CVERecord?id=CVE-2026-93557) | Crítica | No | BECKHOFF |
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | BECKHOFF |
| [CVE-2026-145705](https://www.cve.org/CVERecord?id=CVE-2026-145705) | Alta | No | BECKHOFF |
| [CVE-2026-105519](https://www.cve.org/CVERecord?id=CVE-2026-105519) | Alta | No | BECKHOFF |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/multiples-vulnerabilidades-en-productos-de-beckhoff-1).
