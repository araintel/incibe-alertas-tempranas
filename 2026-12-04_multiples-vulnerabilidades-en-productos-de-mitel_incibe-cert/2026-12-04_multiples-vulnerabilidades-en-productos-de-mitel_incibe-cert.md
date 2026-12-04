---
titulo: "Múltiples vulnerabilidades en productos de Mitel"
slug: "multiples-vulnerabilidades-en-productos-de-mitel"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-04 00:00:00"
fecha_publicacion_iso: "2026-12-04T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Configuración Segura", "Control de acceso", "Explotación", "Telefonía", "Vulnerabilidad"]
cve: []
territorio: "Internacional"
identificador: "INCIBE-2026-985"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel-0"
---


**INCIBE-CERT publicó el 4 de diciembre de 2026 el aviso INCIBE-2026-985 de importancia crítica (5 sobre 5).**

## Recursos afectados

MiCollab, versión 10.3 (10.3.0.18) y anteriores.

MiVoice Business Solution Virtual Instance (MiVB SVI), versión R2.1.0.9-2 y anteriores.

La evaluación de Mitel abarca las versiones con soporte del fabricante.

## Descripción

Mitel ha confirmado la explotación activa de vulnerabilidades en MiCollab y MiVoice Business Solution Virtual Instance (MiVB SVI) y califica la severidad global del aviso como crítica. Los ataques podrían comprometer los servicios de comunicaciones expuestos, especialmente en instalaciones accesibles desde redes no confiables.

## Solución

Aplicar sin demora las medidas del artículo KB000129466, enlazado desde el boletín oficial de Mitel. Dar prioridad a las instalaciones accesibles desde redes no confiables.

MiCollab. Si se utiliza una versión anterior, actualizar a la 10.3 (10.3.0.18). Aplicar a continuación los ajustes y scripts de bastionado indicados por Mitel para restringir el acceso a los servicios afectados.

MiVB SVI. Si se utiliza una versión anterior, actualizar a la R2.1.0.9-2. Aplicar las restricciones de acceso que Mitel indica para este producto y para el modelo de despliegue utilizado.

Estas versiones permiten aplicar las mitigaciones. Los parches definitivos siguen en desarrollo. Las restricciones pueden afectar al funcionamiento de ambos productos, por lo que conviene evaluar su impacto operativo al aplicarlas. Si no se dispone de acceso al artículo, contactar con un socio autorizado de Mitel.

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mitel-0).
