---
titulo: "Desbordamiento de memoria en productos de Schneider Electric"
slug: "desbordamiento-de-memoria-en-productos-de-schneider-electric"
tipo: aviso_sci
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-25 00:00:00"
fecha_publicacion_iso: "2026-11-25T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos SCI"]
etiquetas: ["Actualización", "Código arbitrario", "Configuración Segura", "Desbordamiento", "Java", "Schneider Electric", "Sector energía", "Sistemas de control industrial", "Vulnerabilidad"]
cve: ["CVE-2026-114938"]
territorio: "Internacional"
identificador: "INCIBE-2026-947"
importancia: "Crítica"
importancia_nivel: 5
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-memoria-en-productos-de-schneider-electric"
---


**INCIBE-CERT publicó el 25 de noviembre de 2026 el aviso INCIBE-2026-947 de importancia crítica (5 sobre 5).**

## Recursos afectados

Energy Management System Plus y EcoStruxure Energy Operation, todas las versiones.

PowerChute Network Shutdown, 5.2 y anteriores.

PowerChute Serial Shutdown, 1.6 y anteriores.

PowerChute Network Advanced, 1.0.0 y 1.0.1.

EcoStruxure IT Data Center Expert, desde 9.0, en el servidor físico AP9475 y en los dispositivos virtuales para VMware e Hyper-V.

EcoStruxure IT Gateway, de 1.21.0.6 a 1.24.0.12 y de 2.0.0.20 a 2.3.0.10, extremos incluidos.

## Descripción

Schneider Electric ha publicado 1 vulnerabilidad de severidad crítica en el entorno de ejecución de Java utilizado por varios productos de gestión energética y supervisión de centros de datos. En una configuración afectada, un atacante remoto sin autenticar podría ejecutar código y tomar el control del componente Java, lo que comprometería la confidencialidad, la integridad y la disponibilidad de la aplicación.

## Solución

Energy Management System Plus y EcoStruxure Energy Operation: mientras se prepara la corrección, aplicar las medidas de protección de red del manual incluido en la instalación, restringir el acceso de las cuentas con privilegios de administración y renovar sus credenciales.

PowerChute Network Shutdown y Serial Shutdown: actualizar el Java utilizado por PowerChute a OpenJDK 21.0.13+9 siguiendo la FAQ000284669. Para PowerChute Network Advanced, seguir el procedimiento específico FAQ000284953.

Data Center Expert: restringir el acceso HTTP y HTTPS a equipos o redes de administración de confianza. Para el servidor AP9475, contactar con soporte de Schneider Electric para comprobar el procesador y, si procede, desactivar la optimización vulnerable. La intervención pausa la supervisión durante unos minutos.

Data Center Expert virtual: con la máquina apagada, aplicar el modo de compatibilidad de procesador indicado para el hipervisor. En VMware, utilizar EVC con Intel Cascade Lake o anterior, o AMD Zen 3 o anterior. En Hyper-V, activar la compatibilidad para migrar a un equipo con otra versión de procesador. Volver a iniciar la máquina y comprobar la supervisión.

EcoStruxure IT Gateway: añadir -XX:-UseBASE64Intrinsics en una línea nueva de /gateway/conf/installerCustom.options para la rama 1.x afectada o de /conf/application-gateway-jvm.options para la rama 2.x afectada. Reiniciar el servicio.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938) | Crítica | No | SCHNEIDER ELECTRIC |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos-sci/desbordamiento-de-memoria-en-productos-de-schneider-electric).
