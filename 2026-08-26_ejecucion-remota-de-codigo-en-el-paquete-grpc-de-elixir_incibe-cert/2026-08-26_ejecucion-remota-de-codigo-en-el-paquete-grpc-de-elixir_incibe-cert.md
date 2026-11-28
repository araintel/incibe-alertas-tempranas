---
titulo: "Ejecución remota de código en el paquete gRPC de Elixir"
slug: "ejecucion-remota-de-codigo-en-el-paquete-grpc-de-elixir"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-08-26 00:00:00"
fecha_publicacion_iso: "2026-08-26T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cifrado", "Denegación de servicio - DoS - DDoS", "RCE", "Vulnerabilidad"]
cve: ["CVE-2026-48853"]
territorio: "Internacional"
identificador: "INCIBE-2026-586"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-el-paquete-grpc-de-elixir"
---


**INCIBE-CERT publicó el 26 de agosto de 2026 el aviso INCIBE-2026-586 de importancia crítica (5 sobre 5).**

## Recursos afectados

gRPC Erlang versiones anteriores a la 1.0.0 desde la versión 0.4.0 incluida.

## Descripción

Peter Ullrich ha descubierto una vulnerabilidad en la implementación del protocolo gRPC en Elixir que puede provocar el colapso de todo el nodo BEAM mediante el agotamiento de la tabla de átomos y, cuando un término decodificado fluye hacia un sitio de llamada que lo invoca, lograr la ejecución remota de código en el servidor.

## Solución

Se recomienda actualizar a la versión 1.0.0.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-48853](https://www.cve.org/CVERecord?id=CVE-2026-48853) | Crítica | No | gRPC Elixir |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/ejecucion-remota-de-codigo-en-el-paquete-grpc-de-elixir).
