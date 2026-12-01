# Práctica 3 (RA3 - CE e): Importar y exportar contenidos en distintos formatos

**Módulo:** Implantación de Aplicaciones Web (0376) - 2º ASIX  
**Rama de trabajo:** `ra3-admin`

---

## 1. Preparación y cuatro formatos de intercambio

Se creó el directorio de salida `exportaciones/` en la raíz del repositorio para almacenar los volcados generados durante la práctica sin comprometer la seguridad del repositorio, ya que dicho directorio está excluido mediante `.gitignore`.

| Formato | Contenido principal | Caso de uso habitual |
| :--- | :--- | :--- |
| **WXR (XML)** | Entradas, páginas, categorías, etiquetas, comentarios y autores. | Migrar contenidos editoriales entre instalaciones de WordPress. |
| **CSV** | Datos tabulares planos (una fila por registro). | Analizar listados en hojas de cálculo o importar lotes de usuarios. |
| **JSON (API REST)** | Datos estructurados en pares clave-valor. | Integrar WordPress con aplicaciones móviles, frontends o scripts externos. |
| **SQL** | Estructura completa y registros de las tablas de la base de datos. | Copias de seguridad completas y migraciones íntegras de servidor. |

---

## 2. Exportación del sitio en formato WXR (XML)

Se realizó la exportación completa tanto desde el panel web (*Herramientas → Exportar → Todo el contenido*) como mediante línea de comandos con WP-CLI, contabilizando los elementos exportados:

```bash
$ ./wp export --stdout > exportaciones/sitio_$(date +%Y%m%d).xml
[+] run 1/1
 ✔ Container ra2-cms-db-1 Running                                           0.0s
Container ra2-cms-wpcli-run-09b9c291e402 Creating
Container ra2-cms-wpcli-run-09b9c291e402 Created

$ grep -c '<item>' exportaciones/sitio_*.xml
56

$ grep -o '<wp:post_type>.*</wp:post_type>' exportaciones/sitio_*.xml | sort | uniq -c
     26 <wp:post_type>attachment</wp:post_type>
      8 <wp:post_type>flamingo_contact</wp:post_type>
      2 <wp:post_type>flamingo_inbound</wp:post_type>
      6 <wp:post_type>page</wp:post_type>
      4 <wp:post_type>post</wp:post_type>
      2 <wp:post_type>wp_global_styles</wp:post_type>
      1 <wp:post_type>wp_navigation</wp:post_type>
      4 <wp:post_type>wp_template</wp:post_type>
      2 <wp:post_type>wp_template_part</wp:post_type>
      1 <wp:post_type>wpcf7_contact_form</wp:post_type>
```

* **Análisis:** Se exportaron **56 elementos (`<item>`)** en total. El script `./wp` utiliza `docker compose exec -T` para evitar retornos de carro extra que corrompan el archivo XML.

---

## 3. Importación de contenidos (WXR) y usuarios (CSV)

Se instaló y activó el plugin oficial `wordpress-importer` (v0.9.7), se verificaron los contenidos actuales (entradas, páginas y categorías) y se inspeccionó la estructura de `usuarios.csv` junto con los usuarios del sistema:

```bash
$ ./wp plugin install wordpress-importer --activate
Installing Importador de WordPress (0.9.7)
Descargando el paquete de instalación desde https://downloads.wordpress.org/plugin/wordpress-importer.0.9.7.zip...
Descomprimiendo...
Instalando el plugin...
Plugin instalado correctamente.
Activating 'wordpress-importer'...
Plugin 'wordpress-importer' activated.
Success: Installed 1 of 1 plugins.

$ ./wp post list --post_type=post,page --fields=ID,post_type,post_title,post_author
ID      post_type       post_title      post_author
119     page    ASIX Blog       2
22      post    Configuración paso a paso de un servidor BIND9 en entornos Linux para la resolución de nombres autoritativa de dominios corporativos.        2
20      post    Estrategias de tolerancia a fallos para la asignación dinámica de direcciones IP en arquitecturas de red segmentadas.        2
18      post    Despliegue automatizado de entornos LEMP/LAMP aislados mediante contenedores y persistencia de datos.        2
15      page    Tecnologías     2
13      page    Contacto        2
10      page    Inicio  2
2       page    Sobre el proyecto       2
3       page    Política de privacidad  2

$ ./wp term list category --fields=name,count
name    count
Novedades       2
Sin categoría   0
Tutoriales      1

$ head -n 3 datos/usuarios.csv
user_login,user_email,display_name,first_name,last_name,role
coord.web,coord.web@example.com,Coordinación web,Laura,Ferrer,editor
profe.redes,profe.redes@example.com,Profe de Redes,Vicent,Llorca,author

$ ./wp user list --fields=user_login,display_name,roles
user_login      display_name    roles
alumna.fct      Alumna en prácticas     contributor
coord.web       coord.web       editor
editor_contenido        Redactor Oficial        editor
familia.garcia  familia.garcia  subscriber
profe.redes     Profe de Redes  author
revisor.fp      revisor.fp      revisor
saulwp  saulwp  administrator
```

* **Nota técnica (entorno Windows / Git Bash):** Al pasar rutas POSIX como `/datos/contenidos_asir.xml`, MINGW64 las convierte automáticamente a `C:/Program Files/Git/datos/...`. Para pasar la ruta literal al contenedor Docker en Windows es necesario usar doble barra (`//datos/...`).

---

## 4. Exportación de listados en CSV y JSON

Se extrajeron los listados de entradas y usuarios en formatos estructurados mediante el parámetro `--format` de WP-CLI:

```bash
$ ./wp post list --post_type=post --fields=ID,post_title,post_date,post_status --format=csv > exportaciones/entradas.csv
$ ./wp user list --fields=user_login,user_email,roles --format=json > exportaciones/usuarios.json

$ cat exportaciones/entradas.csv
ID,post_title,post_date,post_status
22,"Configuración paso a paso de un servidor BIND9 en entornos Linux para la resolución de nombres autoritativa de dominios corporativos.","2026-10-16 17:19:22",publish
20,"Estrategias de tolerancia a fallos para la asignación dinámica de direcciones IP en arquitecturas de red segmentadas.","2026-10-16 17:19:04",publish
18,"Despliegue automatizado de entornos LEMP/LAMP aislados mediante contenedores y persistencia de datos.","2026-10-16 17:18:43",publish

$ python -m json.tool exportaciones/usuarios.json | head -n 20
[
    {
        "user_login": "alumna.fct",
        "user_email": "alumna.fct@example.com",
        "roles": "contributor"
    },
    {
        "user_login": "coord.web",
        "user_email": "coord.web@example.com",
        "roles": "editor"
    },
    {
        "user_login": "editor_contenido",
        "user_email": "saubenvid@alu.edu.gva.es",
        "roles": "editor"
    },
    {
        "user_login": "familia.garcia",
        "user_email": "familia.garcia@example.com",
        "roles": "subscriber"
```

---

## 5. Consulta de datos en JSON mediante la API REST

Se consultaron los endpoints públicos de la API REST (`/wp-json/wp/v2/`) mediante `curl` sin autenticación:

```bash
$ curl -s "http://localhost:8080/wp-json/wp/v2/posts?per_page=3&_fields=id,title,link" | python -m json.tool
[
    {
        "id": 22,
        "link": "http://localhost:8080/despliegue-servidor-dns-bind9-ubuntu/",
        "title": {
            "rendered": "Configuraci\u00f3n paso a paso de un servidor BIND9 en entornos Linux para la resoluci\u00f3n de nombres autoritativa de dominios corporativos."
        }
    },
    {
        "id": 20,
        "link": "http://localhost:8080/implementacion-dhcp-failover-relay/",
        "title": {
            "rendered": "Estrategias de tolerancia a fallos para la asignaci\u00f3n din\u00e1mica de direcciones IP en arquitecturas de red segmentadas."
        }
    },
    {
        "id": 18,
        "link": "http://localhost:8080/orquestacion-servidores-web-docker-compose/",
        "title": {
            "rendered": "Despliegue automatizado de entornos LEMP/LAMP aislados mediante contenedores y persistencia de datos."
        }
    }
]

$ curl -s "http://localhost:8080/wp-json/wp/v2/users?_fields=id,name" | python -m json.tool
[
    {
        "id": 2,
        "name": "saulwp"
    }
]
```

* **Análisis:** La API REST expone las 3 últimas entradas publicadas, mientras que en el endpoint `/users` únicamente muestra al usuario `saulwp` (`id: 2`), ya que por privacidad WordPress solo publica en la API a los usuarios que son autores de contenido publicado.

---

## 6. Volcado SQL de `wp_users` y análisis de seguridad

Se exportó únicamente la tabla `wp_users` desde el contenedor de MariaDB y se filtraron los hashes de contraseña almacenados:

```bash
$ docker compose exec -T db sh -c 'mariadb-dump --no-tablespaces -u"$WP_DB_USER" -p"$WP_DB_PASSWORD" "$WP_DB_NAME" wp_users' > exportaciones/wp_users.sql

$ grep -o "'\$wp\$[^']*'" exportaciones/wp_users.sql | head -n 3
'$wp$2y$10$edDrzxbP/TwArhLxGe9WAO5f7YP7KPq9FC5Go/50jt1.teZwMc/mO'
'$wp$2y$10$3u7IHydltMwVjPFEkyYtJumci8zCQyUTiXYpOeDQ4.D/AWbeXWdVW'
'$wp$2y$10$OO8JIKolCez9F9ZmOoyZnegzaaj2nWQ1.QnXGoFVEc3ww5uH0DnTK'

$ git status
On branch ra3-admin
Your branch is up to date with 'origin/ra3-admin'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        datos/

nothing added to commit but untracked files present (use "git add" to track)
```

* **Análisis de seguridad:** Los hashes utilizan cifrado **bcrypt** (`$wp$2y$10$...`). Aunque no son reversibles en texto plano, si el archivo `.sql` cae en manos de un atacante puede ser sometido a ataques de fuerza bruta offline. Gracias a que `exportaciones/` está incluido en `.gitignore`, `git status` confirma que ningún volcado se subirá por error al repositorio remoto.

---

## 7. Pendiente (Paso 8)

* Crear una entrada en la categoría *Prácticas* resumiendo los cuatro formatos, exportarla en WXR e intercambiarla con un compañero/a para su importación cruzada.