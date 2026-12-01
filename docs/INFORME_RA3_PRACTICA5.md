# Informe de Administración de Gestores de Contenidos (RA3)

**Módulo:** Implantación de Aplicaciones Web (0376) — 2º ASIX  
**Rama de trabajo:** `ra3-admin`  
**Fecha de cierre:** 01/12/2026  

---

## Práctica 5: Actualizaciones controladas e informes de acceso

### 1. Procedimiento de seguridad previo (Backup y Git)
Antes de aplicar cambios sobre ninguna capa del stack, se siguió un flujo de actualización controlada y reversible:

1. **Copia de seguridad:** Ejecución de `./scripts/backup.sh`, generando un volcado completo de la base de datos y los archivos de `wp-content`:
   * `backups/db_20261201-232911.sql.gz` (418 KB)
   * `backups/wp-content_20261201-232911.tar.gz` (88 MB)
2. **Aislamiento en Git:** Se verificó que el árbol de trabajo estuviera limpio (incorporando previamente `datos/` y `temas/` al `.gitignore` junto con el informe de la práctica 3) y se creó la rama `ra3-actualizacion` desde `ra3-admin`.

---

### 2. Inventario de versiones (Antes y Después)

| Capa / Componente | Elemento | Versión antes | Versión después | Estado / Observaciones |
| :--- | :--- | :--- | :--- | :--- |
| **Servidor Web** | Nginx | `nginx:stable` | `nginx:stable` | Sin cambios |
| **Base de Datos** | MariaDB | `mariadb:11` | `mariadb:11` | Sin cambios |
| **Intérprete PHP** | PHP (FPM / CLI) | `8.3.9` | `8.4.28` | Actualizada imagen a `php8.4-fpm` / `cli-php8.4` |
| **Núcleo CMS** | WordPress Core | `7.1.4` | `7.1.5` | Actualización menor (`--minor`) y revisión BD (`61833`) |
| **Plugin** | Akismet | `5.3.2` | `5.7.2` | Actualizado vía WP-CLI |
| **Plugin** | Contact Form 7 | `6.2.4.1` (downgrade a `6.2.4`) | `6.2.6` | Probado formulario y guardado en Flamingo |
| **Plugin** | Cookie Law Info | `3.5.9` | `3.5.10` | Actualizado vía WP-CLI |
| **Plugin** | Flamingo | `2.6.4` | `2.6.4` | Ya se encontraba en la última versión |
| **Plugin** | Simple History | `5.36.0` | `5.37.1` | Actualizado vía WP-CLI |
| **Plugin** | WordPress Importer | `0.9.7` | `0.9.7` | Ya se encontraba en la última versión |
| **Plugin** | WPS Limit Login | `1.5.9.4` | `1.5.9.5` | Actualizado vía WP-CLI |
| **Tema** | `saaslauncher` (activo) | `2.0.21` | `2.0.21` | Sin actualizaciones disponibles |
| **Tema** | `iaw-hijo` (inactivo) | `0.1.0` | `0.1.0` | Tema hijo personalizado |

---

### 3. Comportamiento de Docker al actualizar la imagen de PHP
Al actualizar las etiquetas en `docker-compose.yml` hacia `wordpress:php8.4-fpm` y `wordpress:cli-php8.4` y recrear los contenedores con `docker compose up -d`, `php -v` confirmó el salto a **PHP 8.4.28**, mientras que `./wp core version` seguía reportando **7.1.4**.

* **Explicación técnica:** El script de arranque (*entrypoint*) de la imagen oficial de WordPress únicamente copia los archivos del núcleo hacia el volumen persistente (`wp_data`) cuando el directorio está vacío (en el despliegue inicial). Como el volumen ya contenía una instalación operativa, Docker respeta los archivos existentes para proteger los datos y configuraciones del sitio, haciendo necesario actualizar el núcleo desde dentro mediante `./wp core update --minor`.
* **Integridad y validación:** Tras subir el núcleo a **7.1.5** y ejecutar `./wp core update-db`, se lanzó `./wp core verify-checksums`, confirmando que todos los ficheros oficiales coinciden con las sumas criptográficas de `wordpress.org` (`Success: WordPress installation verifies against checksums.`, con el aviso esperado sobre `wp-config-docker.php` propio del entorno Docker). Tras comprobar que `logs/error.log` estaba limpio y que el sitio funcionaba correctamente, se fusionó `ra3-actualizacion` en `ra3-admin`.

---

### 4. Análisis de informes de acceso (Nginx, GoAccess y Simple History)

#### Anatomía del registro de Nginx (`log_format main`)
Según la configuración extraída de `/etc/nginx/nginx.conf`, Nginx registra cada petición HTTP bajo el formato `main`:

```text
$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent "$http_referer" "$http_user_agent" "$http_x_forwarded_for"
```

Tomando como ejemplo una de las peticiones generadas durante las pruebas:
```text
172.21.0.1 - - [01/Dec/2026:22:43:07 +0000] "GET /no-existe HTTP/1.1" 404 159971 "-" "curl/8.16.0" "-"
```
* **`172.21.0.1`**: Dirección IP origen de la conexión (`$remote_addr`, puerta de enlace de la red puente de Docker).
* **`[01/Dec/2026:22:43:07 +0000]`**: Marca temporal de la petición (`$time_local`).
* **`"GET /no-existe HTTP/1.1"`**: Método HTTP, recurso solicitado y protocolo (`$request`).
* **`404`**: Código de respuesta HTTP devuelto (`$status`, recurso no encontrado).
* **`159971`**: Tamaño en bytes del cuerpo de la respuesta (`$body_bytes_sent`).
* **`"curl/8.16.0"`**: Identificador del cliente HTTP (`$http_user_agent`).

#### Métricas extraídas con `scripts/informe-accesos.sh` y GoAccess
El script automatizado procesó `logs/access.log` por terminal y generó el informe visual HTML en `informes/accesos_20261201-2350.html`:

* **Peticiones totales:** 1.204
* **Direcciones IP distintas:** 1 (`172.21.0.1`)
* **Desglose de códigos HTTP:**
  * `200 OK`: 736 peticiones (respuestas correctas y formularios de login fallidos que recargan la página)
  * `304 Not Modified`: 411 peticiones (recursos cacheados por el navegador)
  * `404 Not Found`: 22 peticiones (incluyendo el barrido de prueba `/?p=1..30` y `/no-existe`)
  * `302 Found`: 21 peticiones (redirecciones tras accesos válidos al panel)
  * `301 Moved Permanently`: 11 peticiones
  * `500 Internal Server Error`: 2 peticiones
  * `499 Client Closed Request`: 1 petición
* **URLs más solicitadas:** `/wp-admin/admin-ajax.php` (160 peticiones) y la portada `/` (27 peticiones).
* **Intentos de acceso al panel (`POST /wp-login.php`):** 4 peticiones registradas desde `172.21.0.1`.

#### Comparativa: Nginx/GoAccess frente a Simple History
Ambos registros operan en capas distintas y se complementan para una auditoría completa de seguridad:

| Aspecto | Nginx (`access.log`) + GoAccess | WordPress (`Simple History`) |
| :--- | :--- | :--- |
| **Capa de observación** | Servidor web / Red (peticiones HTTP crudas). | Aplicación / CMS (eventos internos de WordPress). |
| **Identificación** | Registra la **IP origen** (`$remote_addr`), pero desconoce qué usuario de WordPress está detrás. | Registra el **usuario exacto de WordPress** que ejecuta o intenta cada acción. |
| **Visibilidad de ataques** | Permite detectar fuerza bruta por volumen de `POST /wp-login.php` (código `200` si falla, `302` si acierta) y escaneos `404` antes de llegar a PHP. | Muestra el nombre de usuario concreto probado en cada intento fallido de inicio de sesión. |
| **Trazabilidad de cambios** | Solo ve llamadas a URLs administrativas (`/wp-admin/...`). | Detalla qué administrador realizó cada cambio (por ejemplo, la actualización de *Contact Form 7* de `6.2.4` a `6.2.6`). |