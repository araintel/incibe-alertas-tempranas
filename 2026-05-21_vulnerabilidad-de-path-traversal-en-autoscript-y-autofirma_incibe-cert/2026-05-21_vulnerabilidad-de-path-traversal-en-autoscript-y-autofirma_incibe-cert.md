---
titulo: "Vulnerabilidad de Path Traversal en AutoScript y Autofirma"
slug: "vulnerabilidad-de-path-traversal-en-autoscript-y-autofirma"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-05-21 00:00:00"
fecha_publicacion_iso: "2026-05-21T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["0day", "Actualización", "CNA", "Divulgación de información", "Robo de información", "Vulnerabilidad"]
cve: ["CVE-2026-9159"]
territorio: "Internacional"
identificador: "INCIBE-2026-367"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-de-path-traversal-en-autoscript-y-autofirma"
---


**INCIBE-CERT publicó el 21 de mayo de 2026 el aviso INCIBE-2026-367 de importancia alta (4 sobre 5).**

## Recursos afectados

Servicios desplegables junto a AutoScript y Autofirma: módulo afirma-signature- retriever.

## Descripción

INCIBE ha coordinado la publicación de una vulnerabilidad de severidad crítica que afecta al módulo...

## Solución

Identificación de los WAR afectados:Se debe revisar si en los servidores se encuentran desplegados los siguientes archivos:afirma-signature-storage.war

afirma-signature-retriever.war

Otra forma de identificarlos es revisando las siguientes rutas, que se publican en el servidor donde se encuentren instalados estos servicios:https://DOMINIO/afirma-signature-storage/StorageService

https://DOMINIO/afirma-signature-retriever/RetrieveService

Las rutas anteriores aplican si el servlet base es la raíz. En caso alternativo, añada la ruta que proceda después de DOMINIO.

Actualización de los WAR:Si alguno de los WAR anteriores está desplegado, se debe proceder a su actualización con la versión corregida. Los enlaces de descarga son:afirma-signature-storage v1.10

https://administracionelectronica.gob.es/ctt/resources/Soluciones/138/Descargas/afirma-signature-storage-1-10.zip?idIniciativa=138&idElemento=29813

afirma-signature-retriever v1.10

https://administracionelectronica.gob.es/ctt/resources/Soluciones/138/Descargas/afirma-signature-retriever-1-10.zip?idIniciativa=138&idElemento=29814

Pasos recomendados:1.Detener temporalmente el servicio del servidor de aplicaciones.

2. Sustituir los archivos WAR vulnerables por la nueva versión actualizada proporcionada.

3. Eliminar el directorio desplegado asociado si existe (para forzar redeploy).

4. Iniciar nuevamente el servicio.

5. Comprobar que los nuevos servicios se han desplegado correctamente.

Se puede hacer mediante llamadas desde el navegador o mediante CURL accediendo a las URLs:https://DOMINIO/afirma-signature-storage/StorageService?v=2&op=PUT&id=test&dat=SG9sYSBNdW5kbyE=

Devolverá “OK”

https://DOMINIO/afirma-signature-retriever/RetrieveService?v=2&op=GET&id=test

Devolverá “SG9sYSBNdW 5kbyE="

Estos enlaces aplican si el servlet base es la raíz. En caso alternativo, añada la ruta que proceda después de DOMINIO.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-9159](https://www.cve.org/CVERecord?id=CVE-2026-9159) | Alta | No | Agencia Estatal de Administración Digital |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/vulnerabilidad-de-path-traversal-en-autoscript-y-autofirma).
