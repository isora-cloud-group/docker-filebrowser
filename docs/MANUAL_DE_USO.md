# Manual de Operación y Despliegue Paso a Paso — Docker-Filebrowser
### Isora Cloud Group — v1.0.0

> **«Despliegue simple por diseño, sin fragilidad operativa»**
>
> *Guía práctica para desplegar, configurar y operar `docker-filebrowser` de forma segura y sin errores comunes de Docker.*
>
> > [!WARNING]
> > **Aviso de Fin de Soporte y Responsabilidad:** El proyecto oficial `filebrowser/filebrowser` (`v2.63.23`) fue **archivado el `2026-09-01`** y ya **no recibe soporte ni parches de seguridad**. Su uso recomendado es únicamente en **red interna, VPN/túnel o detrás de un reverse proxy autenticado** (`FB_BIND_IP=127.0.0.1`). Este repositorio se entrega **"TAL CUAL" (AS IS)** bajo licencia Apache-2.0; **Isora Cloud Group** y los mantenedores **no se hacen responsables** por la seguridad ni por incidentes derivados del uso de File Browser.

**Componente:** Servicio Contenerizado File Browser  
**Versión:** 1.0.0  
**Licencia:** Apache License, Version 2.0 (Apache-2.0)  
**Titularidad y Arquitectura:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group  
**Ingeniería de IA:** Google Antigravity AI  
**Contacto y Soporte:** `contact@isora.com.co` | `security@isora.com.co`

---

## 📋 Tabla de Contenidos
1. [Requisitos Previos](#1-requisitos-previos)
2. [Paso 1: Configuración de Variables (`.env`)](#2-paso-1-configuración-de-variables-env)
3. [Paso 2: Preparación de Directorios y Permisos](#3-paso-2-preparación-de-directorios-y-permisos)
4. [Paso 3: Despliegue y Verificación de Salud](#4-paso-3-despliegue-y-verificación-de-salud)
5. [Paso 4: Credenciales Iniciales vs. Modo `FB_NOAUTH`](#5-paso-4-credenciales-iniciales-vs-modo-fb_noauth)
6. [Paso 5: Uso Detrás de Reverse Proxy (`FB_BASE_URL`)](#6-paso-5-uso-detrás-de-reverse-proxy-fb_base_url)
7. [Resolución de Problemas Frecuentes](#7-resolución-de-problemas-frecuentes)

---

## 1. Requisitos Previos

1. **Docker Engine >= 24.0** y **Docker Compose >= v2.20** (`docker compose version`).
2. Confirmar el UID y GID del usuario propietario de las carpetas en el servidor Linux:
   ```bash
   id -u && id -g
   ```

---

## 2. Paso 1: Configuración de Variables (`.env`)

Copia la plantilla base y ajústala según tu entorno:

```bash
cp .env.example .env
```

- **`FB_PORT`**: Si se deja vacío en `.env`, Docker Compose usará automáticamente el puerto `8080`.
- **`TZ`**: Por defecto viene en `UTC`. Cámbialo a tu zona horaria local si lo necesitas (ej. `America/Bogota`).
- **`FB_BIND_IP`**: Déjalo en `127.0.0.1` si vas a publicarlo mediante Nginx/Caddy/Traefik; usa `0.0.0.0` solo en redes locales controladas.

---

## 3. Paso 2: Preparación de Directorios y Permisos

Crea los directorios antes de levantar el contenedor para evitar que Docker los cree como `root`:

```bash
mkdir -p files database
```

*(Si montas una ruta del sistema como `/opt/filebrowser/...`, créala con `sudo mkdir -p /opt/filebrowser/files /opt/filebrowser/database && sudo chown -R $(id -u):$(id -g) /opt/filebrowser`).*

Si `PUID` y `PGID` corresponden a tu usuario actual (por defecto `1000:1000`), el contenedor podrá leer y escribir en `./files` y crear `./database/filebrowser.db` sin errores de permisos.

---

## 4. Paso 3: Despliegue y Verificación de Salud

```bash
docker compose up -d
docker compose ps
```

El estado del contenedor debe aparecer como `healthy` en unos segundos gracias al `healthcheck` integrado (`/healthcheck.sh`). Para inspeccionar los logs:

```bash
docker compose logs -f
```

---

## 5. Paso 4: Credenciales Iniciales vs. Modo `FB_NOAUTH`

- **Con autenticación (`FB_NOAUTH=false`, por defecto):**  
  File Browser no lee contraseñas desde variables de entorno al iniciar. Revisa los logs del primer arranque para obtener la contraseña inicial generada o crea/actualiza tu usuario directamente en la base de datos:
  ```bash
  docker compose logs filebrowser
  ```
- **Sin autenticación (`FB_NOAUTH=true`):**  
  Desactiva el login por completo. Úsalo únicamente cuando el acceso esté restringido por red (`127.0.0.1`) o protegido por autenticación externa en el reverse proxy (Cloudflare Access, Authelia, Basic Auth, etc.).

---

## 6. Paso 5: Uso Detrás de Reverse Proxy (`FB_BASE_URL`)

Si deseas servir File Browser bajo una subruta (por ejemplo `https://tu-dominio.com/files`):

1. Configura en `.env`:
   ```env
   FB_BASE_URL=/files
   ```
   *(Debe empezar con `/` y no terminar en `/`).*
2. Recrea el contenedor:
   ```bash
   docker compose up -d --force-recreate
   ```

---

## 7. Resolución de Problemas Frecuentes

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| Error `permission denied` en `/srv` o `/database` | Carpetas creadas como `root` o `PUID`/`PGID` incorrectos | Ejecuta `chown -R $(id -u):$(id -g) files database` y valida `PUID`/`PGID` en `.env` |
| No responde en el navegador desde otra máquina | `FB_BIND_IP=127.0.0.1` | Configura un reverse proxy local o cambia `FB_BIND_IP=0.0.0.0` si es red interna |
| Error al abrir `filebrowser.db` | Se montó un archivo inexistente en versiones previas | Asegúrate de usar `FB_DB_DIR=./database` (directorio) y elimina cualquier carpeta llamada `filebrowser.db` |
