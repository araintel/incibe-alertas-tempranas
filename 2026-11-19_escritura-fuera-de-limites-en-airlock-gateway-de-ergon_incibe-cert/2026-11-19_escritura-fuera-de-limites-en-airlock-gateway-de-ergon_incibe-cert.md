---
titulo: "Escritura fuera de límites en Airlock Gateway de Ergon"
slug: "escritura-fuera-de-limites-en-airlock-gateway-de-ergon"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-19 00:00:00"
fecha_publicacion_iso: "2026-11-19T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Cortafuego", "Denegación de servicio - DoS - DDoS", "Desbordamiento", "Disponibilidad", "RCE", "Web"]
cve: ["CVE-2026-19707"]
territorio: "Internacional"
identificador: "INCIBE-2026-917"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-airlock-gateway-de-ergon"
---


**INCIBE-CERT publicó el 19 de noviembre de 2026 el aviso INCIBE-2026-917 de importancia crítica (5 sobre 5).**

## Recursos afectados

Airlock Gateway 8.5.0 a 8.5.2 y 8.6.0. La exposición requiere que una aplicación protegida tenga habilitada la función Smart Form Protection o los ajustes expertos equivalentes.

## Descripción

Manuel Feifel y Marc Bollhalder, de InfoGuard Labs, han informado sobre 1 vulnerabilidad de severidad crítica. Si una aplicación protegida devuelve contenido HTML controlado por un atacante, la pasarela podría interrumpirse o ejecutar código de forma remota. Esto también podría afectar a la disponibilidad y protección de otras aplicaciones situadas detrás de la misma pasarela.

## Solución

Actualizar Airlock Gateway a 8.5.3 o 8.6.1, según la rama. Para determinar la exposición, revisar las aplicaciones que tienen habilitada la protección de formularios, especialmente las que publican contenido HTML aportado por usuarios.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-19707](https://www.cve.org/CVERecord?id=CVE-2026-19707) | Crítica | No | AIRLOCK BY ERGON |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/escritura-fuera-de-limites-en-airlock-gateway-de-ergon).
