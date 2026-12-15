# Auditoría de Seguridad y Hardening en Entorno Virtualizado

Laboratorio práctico de evaluación de seguridad ofensiva y defensiva realizado en un entorno aislado de VirtualBox con **Kali Linux** (`192.168.1.10/24`) y **Ubuntu Server** (`192.168.1.20/24`) dentro de la red interna `Red-practica`.

---

## 1. Entorno Virtual y Red
Se configuraron las máquinas virtuales en una misma red interna aislada para realizar las pruebas de forma controlada.

![Creación del entorno en VirtualBox](Screenshots/01-Creación%20del%20entorno.png)

---

## 2. Escaneo y Reconocimiento
Tras identificar la IP de la máquina objetivo (`192.168.1.20`), se analizaron sus puertos abiertos y versiones de servicio (`OpenSSH 10.2p1` en `22/tcp` y `Apache httpd 2.4.66` en `80/tcp`).

![Escaneo con Nmap](Screenshots/02-Escaneo_Nmap.png)

---

## 3. Prueba de Fuerza Bruta (SSH)
Se evaluó la resistencia de la autenticación mediante diccionario con **Hydra**. El servicio cortó las conexiones tras **109 intentos fallidos** (`all children were disabled due too many connection errors`).

![Ataque de fuerza bruta con Hydra](Screenshots/03-Hydra_Ataque_fuerza.png)

---

## 4. Prueba de Estrés HTTP (HULK)
Se ejecutó `hulk.py` contra el servicio web y se comprobó con `curl -I` que el servidor mantuvo la respuesta `HTTP/1.1 200 OK` sin interrupción del servicio.

![Prueba de estrés HTTP con HULK](Screenshots/04-Hulk_Vulnerabilidades.png)

---

## 5. Enumeración Web (WhatWeb y Gobuster)
Se identificó la tecnología del servidor y se enumeraron rutas comunes con `Gobuster` (`index.html` con `200 OK`; `.hta`, `.htaccess`, `.htpasswd` y `server-status` con `403 Forbidden`), sin detectar aplicaciones dinámicas ni superficie para inyección SQL.

![Enumeración con WhatWeb](Screenshots/05-Whatweb_Busqueda_webSQL.png)

![Búsqueda de rutas con Gobuster](Screenshots/05_1-Gobuster_Busqueda_Rutas.png)

---

## 6. Documentación Completa y Recomendaciones
* **Informe completo:** Disponible en `64302399_Proyecto final opcion A.docx` dentro de este repositorio.
* **Recomendaciones principales:** Deshabilitar la autenticación por contraseña en SSH en favor de claves públicas y reducir la información de versión expuesta en las cabeceras HTTP.

## Aviso
Proyecto realizado con fines educativos en un entorno virtualizado propio.