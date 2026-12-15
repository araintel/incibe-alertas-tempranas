---
titulo: "Inyección de código en Vault de Autodesk"
slug: "inyeccion-de-codigo-en-vault-de-autodesk"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-14 00:00:00"
fecha_publicacion_iso: "2026-12-14T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Código arbitrario", "Inyección", "Microsoft", "RCE", "Software", "Windows"]
cve: ["CVE-2026-142748"]
territorio: "Internacional"
identificador: "INCIBE-2026-1018"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-vault-de-autodesk"
---


**INCIBE-CERT publicó el 14 de diciembre de 2026 el aviso INCIBE-2026-1018 de importancia crítica (5 sobre 5).**

## Recursos afectados

Vault Basic, todas las versiones.

Vault Professional, todas las versiones.

El alcance corresponde a las instalaciones de Vault Server que utilizan IIS con ASP.NET sobre una versión vulnerable de .NET Framework.

## Descripción

Autodesk ha publicado un boletín sobre 1 vulnerabilidad de severidad crítica en ASP.NET sobre .NET Framework, utilizado por Vault Server. Su explotación podría permitir a un atacante remoto no autenticado ejecutar código en el servidor mediante una petición HTTP manipulada, sin interacción del usuario. El fabricante ha indicado medidas para Vault Basic y Vault Professional y continúa investigando el alcance en sus demás productos y servicios.

## Solución

Autodesk recomienda instalar la actualización de seguridad de .NET Framework publicada por Microsoft el 8 de diciembre de 2026 que corresponda al sistema que aloja Vault Server.

Identificar las versiones de Windows Server y .NET Framework instaladas.

Seleccionar e instalar el paquete aplicable mediante la tabla oficial de actualizaciones de .NET Framework.

Reiniciar el servidor para completar la corrección y comprobar que la actualización específica de .NET Framework consta instalada.

La KB5137285 enlazada desde el boletín de Autodesk corresponde a Windows 10 21H2 y 22H2 con .NET Framework 3.5 y 4.8.1; no debe aplicarse como referencia universal para Windows Server. Debe usarse el paquete que corresponda a cada combinación de sistema y versión de .NET Framework.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) | Crítica | No | AUTODESK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/inyeccion-de-codigo-en-vault-de-autodesk).
