---
titulo: "Escritura fuera de límites en Smart Home Controller II de Bosch"
slug: "escritura-fuera-de-limites-en-smart-home-controller-ii-de-bosch"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-16 00:00:00"
fecha_publicacion_iso: "2026-12-16T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Desbordamiento", "Dispositivo", "IoT", "RCE", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-102440"]
territorio: "Internacional"
identificador: "INCIBE-2026-1028"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-smart-home-controller-ii-de-bosch"
---


**INCIBE-CERT publicó el 16 de diciembre de 2026 el aviso INCIBE-2026-1028 de importancia crítica (5 sobre 5).**

## Recursos afectados

Bosch Smart Home Controller II (BSHC2) con la función opcional Matter Bridge habilitada. El fabricante identifica versiones de firmware afectadas a partir de la 10.21, incluida la 10.37.6259-6144.

## Descripción

Bosch ha publicado 1 vulnerabilidad de severidad crítica en el servicio Matter Bridge de Smart Home Controller II. Si esta función está habilitada, un atacante conectado a la misma red local podría ejecutar código arbitrario en el controlador con los permisos del servicio afectado.

## Solución

Bosch recomienda instalar la última versión de firmware disponible desde la aplicación Smart Home. El apartado de actualización del boletín identifica la versión 10.37.6271-6215 como la primera que incorpora la corrección.

Planificar el reinicio del controlador, ya que el servicio dejará de estar disponible temporalmente.

Instalar la actualización y comprobar la versión en el gestor de paquetes del dispositivo una vez que haya reiniciado.

Si la actualización debe aplazarse, restringir el acceso al puerto TCP 2324 a los equipos de confianza que lo necesiten.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-102440](https://www.cve.org/CVERecord?id=CVE-2026-102440) | Crítica | No | BOSCH |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/escritura-fuera-de-limites-en-smart-home-controller-ii-de-bosch).
