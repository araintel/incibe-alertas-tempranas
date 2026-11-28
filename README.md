# Alertas tempranas de INCIBE-CERT

Archivo de los avisos de seguridad de [INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana) recogidos por el Radar de [Araintel](https://araintel.com) desde enero de 2026: avisos generales y avisos SCI (sistemas de control industrial).

## Estructura

Cada aviso vive en su propia carpeta:

```
AAAA-MM-DD_slug_incibe-cert/
└── AAAA-MM-DD_slug_incibe-cert.md   # aviso en Markdown con metadatos (identificador, importancia, fecha, CVE)
```

Los avisos SCI llevan el sufijo `_incibe-cert-sci`. Cada aviso recoge lo mismo que su tarjeta en el Radar de Araintel: recursos afectados, descripción, solución y tabla de CVE (severidad, explotación y fabricante), con el enlace al aviso original de INCIBE-CERT.

Las carpetas siguen el orden cronológico de publicación.

## Actualización

El archivo se actualiza solo varias veces al día con los avisos que recoge el Radar de Araintel. Si un aviso cambia, se actualiza su fichero; ningún aviso se borra.

## Más información

- [Índice de avisos (más recientes primero)](INDEX.md)
- [Cómo contribuir](CONTRIBUTING.md)
- [Seguridad](SECURITY.md)

## Licencia y condiciones de uso

Los avisos son contenido de INCIBE y se reproducen según su [aviso legal](https://www.incibe.es/incibe/aviso-legal): con INCIBE citado como fuente, enlace al aviso original y sin uso comercial. Quien los reutilice debe cumplir las mismas condiciones. Detalle en [LICENSE](LICENSE).
