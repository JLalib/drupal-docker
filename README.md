# 🐘 Drupal Docker | CMS Open Source

[![GitHub Stars](https://img.shields.io/github/stars/drupal/drupal?style=social)](https://github.com/drupal/drupal)
[![Docker Pulls](https://img.shields.io/docker/pulls/drupal?style=flat-square)](https://hub.docker.com/_/drupal)
[![License](https://img.shields.io/github/license/drupal/drupal?style=flat-square)](https://github.com/drupal/drupal/blob/11.x/core/LICENSE.txt)
[![Drupal Version](https://img.shields.io/badge/Drupal-11.x-blue?style=flat-square&logo=drupal)](https://www.drupal.org/project/drupal)

## 📋 Descripción general

**Drupal** es una plataforma de gestión de contenido (CMS) open source que permite crear una amplia variedad de sitios web, desde weblogs personales hasta grandes portales comunitarios. Desarrollada por una comunidad internacional desde 2001 en [Drupal.org](https://www.drupal.org), este repositorio es un espejo verbatim del repositorio principal en GitLab (git.drupal.org) y no acepta pull requests directamente.

Este proyecto Docker proporciona una instalación lista para producción de Drupal con base de datos MariaDB, optimizada para entornos self-hosted y homelabs.

## ✨ Características principales

- 🏗️ **Arquitectura modular extensible** — Miles de módulos gratuitos en Drupal.org que amplían el núcleo sin programar
- 🌍 **Comunidad global y gobernanza** — Desarrollo colaborativo en GitLab con issue forks y merge requests
- 📝 **Registro de cambios detallado** — Change records documentados desde 2011 para cada versión
- 🔒 **Proceso de seguridad establecido** — Avisos de seguridad con feed RSS, email y equipo dedicado
- 📚 **Documentación y soporte extensos** — Guías, API references, directorio de +1000 proveedores de servicios
- ⚖️ **Licencia open source** — Código bajo licencia GPL v2+ (ver `core/LICENSE.txt`)
- 🐳 **Dockerizado para producción** — Stack completo con PHP-FPM, Nginx/Apache y MariaDB
- 🔧 **Gestión vía Composer** — Dependencias del núcleo y módulos contribuidos controladas con `composer.json`/`composer.lock`

## 📋 Requisitos del sistema

- **Docker Engine** ≥ 20.10 / **Docker Compose** ≥ 2.0
- **RAM** mínima 2 GB (recomendado 4 GB+ para producción)
- **Espacio en disco** ≥ 5 GB (base + módulos + archivos)
- **Puertos** 80/443 (web), 3306 (BD - solo interno)
- **Arquitectura** amd64 / arm64 (multi-arch)

## 🐳 Instalación

### Clonar repositorio espejo (solo lectura)
```bash
git clone https://github.com/drupal/drupal.git
cd drupal
```

### Despliegue con Docker Compose (recomendado)
```bash
# Copiar archivo de entorno de ejemplo
cp .env.example .env

# Editar variables obligatorias
nano .env

# Levantar stack completo
docker compose up -d

# Ver logs de instalación
docker compose logs -f drupal
```

### `docker-compose.yml` incluido
```yaml
version: '3.8'

services:
  drupal:
    image: drupal:11-php8.3-apache
    container_name: drupal
    restart: unless-stopped
    environment:
      - DRUPAL_DATABASE_HOST=database
      - DRUPAL_DATABASE_NAME=${DB_NAME:-drupal}
      - DRUPAL_DATABASE_USER=${DB_USER:-drupal}
      - DRUPAL_DATABASE_PASSWORD=${DB_PASSWORD}
      - DRUPAL_DATABASE_PREFIX=${DB_PREFIX:-}
      - DRUPAL_HASH_SALT=${DRUPAL_HASH_SALT}
      - DRUPAL_TRUSTED_HOST_PATTERNS=${TRUSTED_HOST_PATTERNS:-^localhost$}
      - PHP_MEMORY_LIMIT=${PHP_MEMORY_LIMIT:-256M}
      - PHP_MAX_EXECUTION_TIME=${PHP_MAX_EXECUTION_TIME:-240}
      - PHP_UPLOAD_MAX_FILESIZE=${PHP_UPLOAD_MAX_FILESIZE:-64M}
      - PHP_POST_MAX_SIZE=${PHP_POST_MAX_SIZE:-64M}
    volumes:
      - drupal_modules:/var/www/html/modules
      - drupal_profiles:/var/www/html/profiles
      - drupal_themes:/var/www/html/themes
      - drupal_sites:/var/www/html/sites
      - drupal_private:/var/www/html/private
      - ./config/php.ini:/usr/local/etc/php/conf.d/custom.ini:ro
    ports:
      - "${HTTP_PORT:-80}:80"
      - "${HTTPS_PORT:-443}:443"
    depends_on:
      database:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost/ || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    networks:
      - drupal_net

  database:
    image: mariadb:11
    container_name: drupal_db
    restart: unless-stopped
    command: >
      --innodb-buffer-pool-size=256M
      --max-connections=200
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
    environment:
      - MYSQL_DATABASE=${DB_NAME:-drupal}
      - MYSQL_USER=${DB_USER:-drupal}
      - MYSQL_PASSWORD=${DB_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
    volumes:
      - drupal_db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - drupal_net

volumes:
  drupal_modules:
  drupal_profiles:
  drupal_themes:
  drupal_sites:
  drupal_private:
  drupal_db_data:

networks:
  drupal_net:
    driver: bridge
```

### `.env.example` (variables requeridas)
```env
# Base de datos
DB_NAME=drupal
DB_USER=drupal
DB_PASSWORD=cambia_esta_password_segura
DB_ROOT_PASSWORD=cambia_root_password_segura
DB_PREFIX=

# Drupal
DRUPAL_HASH_SALT=genera_un_hash_largo_aleatorio_aqui
TRUSTED_HOST_PATTERNS=^localhost$|^tudominio\.com$

# PHP
PHP_MEMORY_LIMIT=256M
PHP_MAX_EXECUTION_TIME=240
PHP_UPLOAD_MAX_FILESIZE=64M
PHP_POST_MAX_SIZE=64M

# Puertos
HTTP_PORT=80
HTTPS_PORT=443
```

## ⚙️ Configuración

1. **Generar credenciales seguras** — Usa `openssl rand -base64 32` para `DB_PASSWORD`, `DB_ROOT_PASSWORD` y `DRUPAL_HASH_SALT`
2. **Configurar `TRUSTED_HOST_PATTERNS`** — Añade tus dominios reales (ej: `^drupal\.midominio\.com$|^www\.midominio\.com$`)
3. **Ajustar límites PHP** — Modifica `PHP_MEMORY_LIMIT`, `UPLOAD_MAX_FILESIZE` según necesidades
4. **Habilitar HTTPS** — Configura reverse proxy (Traefik/Nginx Proxy Manager) con certificados Let's Encrypt
5. **Persistencia de datos** — Los volúmenes Docker guardan módulos, temas, sites y base de datos
6. **Configurar backups** — Programa dumps de `drupal_db_data` y sincroniza volúmenes de archivos
7. **Actualizaciones** — Usa `docker compose pull && docker compose up -d` para imágenes; `composer update` dentro del contenedor para código

## 🚀 Primeros pasos

1. **Clona y prepara entorno**
   ```bash
   git clone https://github.com/drupal/drupal.git mi-drupal
   cd mi-drupal
   cp .env.example .env
   ```
2. **Edita `.env`** con tus contraseñas y dominios (ver sección Configuración)
3. **Inicia el stack**
   ```bash
   docker compose up -d
   ```
4. **Accede al instalador web** — Abre `http://localhost` (o tu dominio) y sigue el asistente de Drupal
5. **Completa la instalación** — Selecciona idioma, perfil (Standard/Minimal), configura BD (usa `database` como host), crea cuenta admin
6. **Verifica estado** — En `/admin/reports/status` confirma que no hay advertencias críticas
7. **Instala módulos esenciales** — Admin Toolbar, Pathauto, Metatag, Backup and Migrate, etc.
8. **Configura caché y rendimiento** — Activa caché de páginas, agregación CSS/JS en `/admin/config/development/performance`

## 💡 Casos de uso

- 📝 **Blogs personales y sitios web personales** — Publicación sencilla con editor visual
- 👥 **Sitios web comunitarios de gran escala** — Foros, perfiles, actividad social (ej: Drupal.org)
- 🏢 **Portales corporativos y gubernamentales** — Accesibilidad WCAG, multi-idioma, workflows de publicación
- 🛒 **Plataformas de comercio electrónico** — Drupal Commerce (módulo contribuido) para tiendas completas
- 🏛️ **Sistemas de gestión de contenido empresarial** — Integración LDAP/SAML, revisiones, permisos granulares
- 🌐 **Sitios multilingües y multisite** — Núcleo soporta +100 idiomas y multi-sitio desde una sola instalación

## 🔒 Acceso remoto seguro

> **Recomendado**: No expongas puertos directamente. Usa un reverse proxy con TLS.

### Opción A: Traefik (labels en docker-compose.yml)
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.drupal.rule=Host(`drupal.tudominio.com`)"
  - "traefik.http.routers.drupal.tls.certresolver=letsencrypt"
  - "traefik.http.services.drupal.loadbalancer.server.port=80"
```

### Opción B: Nginx Proxy Manager
1. Añade red `npm_net` al servicio `drupal`
2. Crea Proxy Host en NPM → `drupal:80` → SSL Let's Encrypt → Force SSL

### Opción C: Tailscale Funnel (zero-config)
```bash
tailscale funnel 80
# Acceso en https://<tu-machine>.ts.net
```

## 🛠️ Gestión y mantenimiento

### Actualizaciones de seguridad
```bash
# Suscríbete a avisos: https://www.drupal.org/security/rss.xml
# Actualizar imagen base
docker compose pull && docker compose up -d

# Actualizar código Drupal (dentro del contenedor)
docker compose exec drupal composer update --no-dev
docker compose exec drupal drush updb -y
docker compose exec drupal drush cr
```

### Backup y restore
```bash
# Backup BD
docker compose exec database mariadb-dump -u${DB_USER} -p${DB_PASSWORD} ${DB_NAME} > backup_$(date +%F).sql

# Backup volúmenes (archivos)
docker run --rm -v drupal_sites:/data -v $(pwd):/backup alpine tar czf /backup/sites_$(date +%F).tar.gz /data

# Restore BD
docker compose exec -T database mariadb -u${DB_USER} -p${DB_PASSWORD} ${DB_NAME} < backup_2024-01-15.sql
```

### Comandos útiles (Drush)
```bash
# Limpiar caché
docker compose exec drupal drush cr

# Estado del sitio
docker compose exec drupal drush status

# Ejecutar cron
docker compose exec drupal drush cron

# Importar configuración
docker compose exec drupal drush cim -y

# Ver logs
docker compose logs -f drupal
```

## 📝 Licencia

Este proyecto se distribuye bajo la **licencia GPL v2 o posterior**, igual que Drupal core. Consulta [`core/LICENSE.txt`](https://github.com/drupal/drupal/blob/11.x/core/LICENSE.txt) para el texto completo. La marca "Drupal" es una marca registrada de Dries Buytaert — ver [política de marca](https://www.drupal.com/trademark).

---

> 📖 **Artículo original**: [Drupal: Plataforma de gestión de contenido open source](https://genbyte.blogspot.com/2026/11/drupal-plataforma-de-gestion-de.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> ⭐ **Si te sirve, dale una estrella al repo y suscríbete al canal**