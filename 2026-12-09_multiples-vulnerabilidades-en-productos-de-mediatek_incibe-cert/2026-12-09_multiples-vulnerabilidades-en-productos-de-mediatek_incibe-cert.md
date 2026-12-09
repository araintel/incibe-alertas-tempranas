---
titulo: "Múltiples vulnerabilidades en productos de MediaTek"
slug: "multiples-vulnerabilidades-en-productos-de-mediatek"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-12-09 00:00:00"
fecha_publicacion_iso: "2026-12-09T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Comunicaciones y redes", "Desbordamiento", "Escalada de privilegios", "Hardware", "Móvil", "Vulnerabilidad"]
cve: ["CVE-2026-68592", "CVE-2026-68593", "CVE-2026-68594"]
territorio: "Internacional"
identificador: "INCIBE-2026-995"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mediatek-2"
---


**INCIBE-CERT publicó el 9 de diciembre de 2026 el aviso INCIBE-2026-995 de importancia crítica (5 sobre 5).**

## Recursos afectados

Las 3 vulnerabilidades críticas afectan al módem de los siguientes conjuntos de chips de MediaTek.

MT2716, MT2718, MT2735, MT2737, MT6739, MT6761, MT6762, MT6763, MT6765, MT6767, MT6768, MT6769, MT6771, MT6779, MT6781, MT6783, MT6785, MT6789, MT6833, MT6835, MT6853, MT6855, MT6858, MT6873, MT6875, MT6877, MT6878, MT6879, MT6880, MT6881, MT6883, MT6885, MT6886, MT6889, MT6890, MT6891, MT6893, MT6895, MT6896, MT6897, MT6899, MT6980, MT6982, MT6983, MT6985, MT6986, MT6988, MT6989, MT6990, MT6991, MT6993, MT8385, MT8666, MT8667, MT8668, MT8673, MT8675, MT8676, MT8678, MT8755, MT8765, MT8766, MT8766R, MT8768, MT8771, MT8775, MT8781, MT8781X, MT8786, MT8788E, MT8791, MT8791T, MT8792, MT8793, MT8796, MT8797, MT8798, MT8799, MT8863, MT8873, MT8875, MT8883, MT8893, MT8910.

Las demás afectan, según el modelo, a componentes de conectividad inalámbrica, gráficos, cámara, vídeo, arranque y memoria, entre otros. Comprobar la relación de chips por CVE del boletín de MediaTek.

## Descripción

MediaTek ha publicado 80 vulnerabilidades, 3 de severidad crítica, 34 altas y 43 medias según la clasificación del fabricante. En los 3 fallos críticos, un atacante que controlase una estación base falsa podría elevar privilegios de forma remota si el dispositivo se conectara a ella, sin intervención del usuario.

## Solución

Instalar la actualización que el fabricante del dispositivo haya publicado para el modelo y la región correspondientes. MediaTek ya ha facilitado las correcciones a los fabricantes. En equipos gestionados, verificar que el paquete incorpora MOLY01879769, MOLY01878945 y MOLY01874020 cuando corresponda. Si no está disponible, solicitar al proveedor la fecha de integración.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-68592](https://www.cve.org/CVERecord?id=CVE-2026-68592) | Crítica | No | MEDIATEK |
| [CVE-2026-68593](https://www.cve.org/CVERecord?id=CVE-2026-68593) | Crítica | No | MEDIATEK |
| [CVE-2026-68594](https://www.cve.org/CVERecord?id=CVE-2026-68594) | Crítica | No | MEDIATEK |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/multiples-vulnerabilidades-en-productos-de-mediatek-2).
