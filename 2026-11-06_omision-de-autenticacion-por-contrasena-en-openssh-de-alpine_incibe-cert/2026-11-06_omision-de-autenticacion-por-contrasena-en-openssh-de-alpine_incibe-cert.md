---
titulo: "Omisión de autenticación por contraseña en OpenSSH de Alpine Linux"
slug: "omision-de-autenticacion-por-contrasena-en-openssh-de-alpine-linux"
tipo: aviso
estado: publish
autor: "INCIBE-CERT"
fecha_publicacion: "2026-11-06 00:00:00"
fecha_publicacion_iso: "2026-11-06T00:00:00+00:00"
categoria_especifica: alerta_temprana
categorias: ["Avisos de seguridad"]
etiquetas: ["Actualización", "Autenticación", "Vulnerabilidad"]
cve: ["CVE-2026-123158"]
territorio: "Internacional"
identificador: "INCIBE-2026-842"
importancia: "Alta"
importancia_nivel: 4
url_original: "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-por-contrasena-en-openssh-de-alpine-linux"
---


**INCIBE-CERT publicó el 6 de noviembre de 2026 el aviso INCIBE-2026-842 de importancia alta (4 sobre 5).**

## Recursos afectados

Alpine Linux 3.16 a 3.24 y edge, con paquetes OpenSSH anteriores a los indicados en Solución, cuando concurran estas condiciones:

El servidor usa openssh-server sin PAM o openssh-server-pam con UsePAM no.

La autenticación por contraseña está habilitada.

Existe una cuenta cuyo campo de contraseña contiene * y otra cuenta local con un hash de contraseña $5$ o $6$.

## Descripción

Özgün Kültekin, de Wakefield, ha informado sobre una vulnerabilidad de severidad alta. Un atacante podría iniciar sesión en cuentas sin contraseña configurada en los sistemas afectados.

## Solución

Actualizar el paquete openssh a la versión corregida de la rama correspondiente:

edge — 10.6_p2-r0.

3.24 — 10.3_p1-r2.

3.23 — 10.2_p1-r1.

3.22 — 10.0_p1-r11.

3.21 — 9.9_p2-r1.

3.20 — 9.7_p1-r6.

3.19 — 9.6_p1-r3.

3.18 — 9.3_p2-r4.

3.17 — 9.1_p1-r7.

3.16 — 9.0_p1-r6.

Reiniciar el servicio tras instalar el paquete con rc-service sshd restart.

Si la actualización debe aplazarse, comprobar el acceso mediante clave, establecer PasswordAuthentication no en la configuración efectiva de sshd y reiniciar el servicio. Consultar el aviso de Alpine Linux.

## CVE

| CVE | Severidad | Explotación | Fabricante |
|---|---|---|---|
| [CVE-2026-123158](https://www.cve.org/CVERecord?id=CVE-2026-123158) | Alta | No | Alpine Linux |

Más información en el [aviso original de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos/omision-de-autenticacion-por-contrasena-en-openssh-de-alpine-linux).
