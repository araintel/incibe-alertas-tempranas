---
titulo: "Múltiples vulnerabilidades en MiCollab de Mitel"
slug: "multiples-vulnerabilidades-en-micollab-de-mitel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-06-18 00:00:00"
fecha_publicacion_iso: "2026-06-18T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Inyección", "RCE", "SSRF", "Vulnerabilidad"]
cve: []
territorio: "Internacional"
identificador: "INCIBE-2026-441"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-micollab-de-mitel-1"
---


**INCIBE-CERT publicó el 18 de junio de 2026 el aviso INCIBE-2026-441 de importancia crítica (5 sobre 5).**

## Recursos afectados

MiCollab: 10.0 (10.0.0.26) a 10.2 SP1 FP1 (10.2.1.102) y 9.8 SP3 FP1 (9.8.3.103) y anteriores;

Instancia virtual de la solución empresarial MiVoice (MiVB SVI): 2.1.0.9-2 y versiones anteriores.

## Descripción

Mitel ha publicado 12 vulnerabilidades: 11 de severidad crítica y una alta que, en caso de ser explotadas, podrían permitir a un atacante, ejecutar comandos arbitrarios dentro del sistema, ver, corromper o eliminar configuraciones, aprovechar las conexiones y los permisos disponibles, ejecutar comandos SQL arbitrarios en la base de datos y obtener acceso no autorizado a archivos arbitrarios.

## Solución

MiCollab: actualizar a la versión 10.2 SP1 FP2 (10.2.1.205) o a la versión 9.8 SP3 FP2 (9.8.3.203), o a versione posteriores.

Para MIVB SVI 2.x, actualizar a la versión 2.1.0.9-4 o a versiones posteriores.

Para MiVB SVI 1.0, actualizar individualmente el módulo del servidor UC MiCollab Client Service 9.8.3.203 desde el panel Módulos del administrador del servidor SVI.

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-micollab-de-mitel-1).
