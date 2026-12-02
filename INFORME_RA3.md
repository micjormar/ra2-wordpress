Salida del validador: 

Congratulations!

    [Valid RSS] This is a valid RSS feed.

Recommendations

This feed is valid, but interoperability with the widest range of feed readers could be improved by implementing the following recommendations.

    line 12, column 87: Self reference doesn't match document location [help]

        ... rel="self" type="application/rss+xml" />
                                                     ^


## 4. Importación y exportación de contenidos en distintos formatos (Práctica 3)

### 4.1. Comparativa de formatos utilizados

| Formato | Contenido que transporta | Caso de uso principal |
| :--- | :--- | :--- |
| **WXR (XML de WordPress)** | Entradas, páginas, categorías, etiquetas, comentarios y autores | Migrar o intercambiar contenido editorial entre sitios WordPress |
| **CSV** | Datos tabulares planos (una fila por registro) | Exportar listados a hojas de cálculo o realizar altas/actualizaciones masivas de usuarios |
| **JSON (API REST)** | Datos estructurados clave-valor | Integración con aplicaciones externas, móviles o el propio editor de bloques |
| **SQL** | Estructura y registros completos de la base de datos | Copias de seguridad íntegras y migraciones completas del sitio |

### 4.2. Exportación e importación en formato WXR

* **Exportación del sitio:** Se ha generado una exportación completa tanto desde el panel (*Herramientas → Exportar*) como mediante WP-CLI (`./wp export --stdout > exportaciones/sitio_AAAAMMDD.xml`), contabilizando los elementos `<item>` por tipo de contenido (`post`, `page`, `nav_menu_item`, `wp_template`, `wpcf7_contact_form`).
  * Total de elementos exportados: `[COMPLETAR: nº de <item>]` (`[COMPLETAR: desglose de post, page, etc.]`).
* **Importación de contenidos de ejemplo:** Tras instalar y activar el plugin oficial `wordpress-importer`, se ha importado el fichero `datos/contenidos_asir.xml` con la opción `--authors=create`, creando o asociando automáticamente los autores existentes e incorporando 6 entradas nuevas (*Noticias*, *Eventos*, *Prácticas*) y 2 páginas (*Horario del ciclo* y *Normas del aula técnica*).

### 4.3. Gestión de usuarios mediante CSV

Se ha importado el fichero `datos/usuarios.csv` mediante `./wp user import-csv /datos/usuarios.csv`:

* Los usuarios ya existentes (como `coord.web` o `profe.redes`) se actualizaron sin duplicarse (`Success: Updated user...`), y los nuevos se crearon (`Success: Created user...`), alcanzando un total de `[COMPLETAR: nº total, aprox. 12]` usuarios.
* **Seguridad:** El fichero CSV no incluye contraseñas; WordPress genera automáticamente una contraseña aleatoria para cada usuario nuevo, evitando exponer credenciales en texto plano.

### 4.4. Exportación de listados (CSV/JSON) y consulta a la API REST

* Se han exportado listados filtrados mediante WP-CLI (`--format=csv` para `exportaciones/entradas.csv` y `--format=json` para `exportaciones/usuarios.json`), verificando la codificación UTF-8 y la estructura JSON válida con `python3 -m json.tool`.
* Se ha comprobado el acceso público de solo lectura a la API REST de WordPress (`/wp-json/wp/v2/posts` y `/wp-json/wp/v2/users`), obteniendo en JSON las últimas entradas y los autores con contenido publicado sin necesidad de autenticación.

### 4.5. Volcado SQL parcial y seguridad de credenciales

Al exportar únicamente la tabla de usuarios mediante `mariadb-dump` (`exportaciones/wp_users.sql`), se comprueba que el campo `user_pass` almacena los hashes cifrados con bcrypt (cadenas que comienzan por `$wp$2y$...`). Aunque no son reversibles directamente, sí podrían sufrir ataques de fuerza bruta si se filtran; por este motivo, tanto `exportaciones/` como `backups/` están incluidos en `.gitignore` y nunca se suben al repositorio.

### 4.6. Intercambio cooperativo de contenidos

* Se ha redactado y publicado una entrada en la categoría **Prácticas** resumiendo la utilidad de los cuatro formatos (WXR, CSV, JSON y SQL).
* Tras exportarla filtrando por categoría, se ha intercambiado el archivo XML con `[COMPLETAR: nombre de tu pareja]` e importado su entrada en nuestro sitio mediante *Herramientas → Importar → WordPress*, conservando su autoría original.

---

## 5. Plantillas y temas hijos (Práctica 4)

### 5.1. Creación y activación del tema hijo (`iaw-hijo`)

A partir del tema de bloques padre `twentytwentyfive`, se ha generado y activado el tema hijo mediante WP-CLI (`./wp scaffold child-theme iaw-hijo --parent_theme=twentytwentyfive --theme_name="IAW Hijo" --activate`).

Posteriormente, se ha copiado el fichero `theme.json` en `wp-content/themes/iaw-hijo/theme.json` (versionado también en `temas/iaw-hijo/theme.json` del repositorio) para sobrescribir la paleta de colores global del sitio (fondo `#F4F7FA`, texto principal `#21295C` y enlaces `#065A82`).

### 5.2. Personalización de plantillas y partes de plantilla

Desde el Editor del Sitio (*Apariencia → Editor*) se han realizado las siguientes modificaciones:

1. **Plantilla *Entradas individuales*:** Se han añadido los bloques *Autor de la entrada* y *Categorías* debajo del título, afectando exclusivamente a la visualización de las entradas.
2. **Parte de plantilla *Pie*:** Se ha modificado el texto para mostrar *"Ciclo ASIR · Implantación de Aplicaciones Web"* junto al año, reflejándose de forma global en todas las páginas que incluyen dicha parte.
3. **Plantilla personalizada *Página informativa*:** Se ha creado una nueva plantilla sin barra lateral ni comentarios, con cabecera, título, contenido a ancho amplio y pie, asignándola únicamente a la página *Horario del ciclo*.

### 5.3. Dónde se almacenan los cambios

Al inspeccionar el sistema de archivos (`wp-content/themes/iaw-hijo/`) y la base de datos (`./wp post list --post_type=wp_template,wp_template_part`), se comprueba que:

* Los ficheros físicos del tema hijo (`style.css`, `functions.php` y `theme.json`) **no se modifican** al editar desde la interfaz web.
* Todas las personalizaciones realizadas en el Editor del Sitio se almacenan en la base de datos como entradas de tipo `wp_template` y `wp_template_part` (por ejemplo, `single`, `footer` y `wp-custom-template-pagina-informativa`).
* **Implicación práctica:** Los volcados SQL incluyen el diseño personalizado del sitio, y la opción *Restablecer* del editor elimina el registro de la base de datos para volver a usar la definición original en disco.

---

## 6. Sindicación de contenidos: RSS y Atom (Práctica 4)

### 6.1. Comparativa técnica y ejemplos reales de los canales

| Característica | RSS 2.0 (`/feed/`) | Ejemplo real (canal propio) | Atom 1.0 (`/feed/atom/`) | Ejemplo real (canal propio) |
| :--- | :--- | :--- | :--- | :--- |
| **Elemento raíz** | `<rss><channel>` | `<rss version="2.0" ...><channel>` | `<feed>` | `<feed xmlns="http://www.w3.org/2005/Atom" xml:lang="es">` |
| **Cada entrada** | `<item>` | `<item><title>...</title>...</item>` | `<entry>` | `<entry><title type="html">...</title>...</entry>` |
| **Fecha** | `<pubDate>` (RFC 822) | `<pubDate>[COMPLETAR: ej. Tue, 03 Nov 2026 15:00:00 +0000]</pubDate>` | `<updated>` / `<published>` (ISO 8601) | `<updated>[COMPLETAR: ej. 2026-11-03T15:00:00Z]</updated>` |
| **Identificador** | `<guid>` (opcional) | `<guid isPermaLink="false">http://localhost:8080/?p=1</guid>` | `<id>` (obligatorio) | `<id>http://localhost:8080/?p=1</id>` |
| **Estándar** | Especificación de Harvard | RSS 2.0 | RFC 4287 del IETF | Atom 1.0 |

### 6.2. Configuración y validación del feed

* En *Ajustes → Lectura* se ha configurado el canal para mostrar un máximo de **5 elementos** (`posts_per_rss = 5`) e incluir únicamente el **extracto** (`rss_use_excerpt = 1`), eliminando las etiquetas `<content:encoded>` con el texto completo.
* El canal se ha validado con el servicio oficial del **W3C Feed Validation Service**, superando la comprobación (*"This is a valid RSS feed"*).

### 6.3. Integración como productor y como consumidor

* **Como productor:** Se ha añadido el bloque *Iconos sociales* con el icono RSS apuntando a la ruta relativa `/feed/` en la parte de plantilla *Pie*, además de un enlace de suscripción específico para la categoría de eventos (`/category/eventos/feed/`). El uso de rutas relativas garantiza su funcionamiento tanto en local como en entornos con dominio público.
* **Como consumidor:** Se ha creado la página *Noticias del sector* incorporando dos bloques RSS:
  1. Canal oficial de WordPress (`https://wordpress.org/news/feed/`), configurado a 5 elementos con fecha y extracto.
  2. Canal del sitio de mi pareja (`[COMPLETAR: URL o http://IP-PAREJA:8080/feed/]`), utilizando su IP/dirección accesible en red en lugar de `localhost` (ya que quien realiza la petición HTTP es el contenedor `wordpress` y para él `localhost` apunta a sí mismo).

---

## 7. Actualizaciones controladas del stack (Práctica 5)

### 7.1. Procedimiento aplicado

Para garantizar una actualización segura y reversible, se ha seguido un flujo controlado en seis pasos:

1. **Inventario inicial** de versiones de imágenes, núcleo, plugins y temas.
2. **Copia de seguridad previa** (`./scripts/backup.sh`) en el mismo día.
3. **Aislamiento en rama Git** (`git switch -c ra3-actualizacion`).
4. **Actualización progresiva capa a capa** (plugins → imagen PHP → núcleo de WordPress).
5. **Verificación funcional y de logs** (`logs/error.log` y comprobación de checksums).
6. **Fusión** de los cambios validados en `ra3-admin` (`git merge ra3-actualizacion`).

### 7.2. Inventario de versiones (antes y después)

| Capa / Componente | Versión antes | Versión después | Método / Estado |
| :--- | :--- | :--- | :--- |
| **Imagen PHP (WordPress)** | `wordpress:7.1-php8.3-fpm` (PHP 8.3.x) | `wordpress:7.1-php8.4-fpm` (PHP 8.4.x) | Cambio en `docker-compose.yml` + `pull` y `up -d` |
| **Imagen WP-CLI** | `wordpress:cli-php8.3` | `wordpress:cli-php8.4` | Cambio en `docker-compose.yml` + `pull` y `up -d` |
| **Núcleo de WordPress** | `[COMPLETAR: ej. 7.1.x]` | `[COMPLETAR: ej. 7.1.x]` | `./wp core update --minor` + `update-db` + `verify-checksums` |
| **Plugin `contact-form-7`** | `[COMPLETAR: versión anterior instalada]` | `[COMPLETAR: versión actualizada]` | `./wp plugin update --all` |
| **Resto de plugins** | `[COMPLETAR: versiones iniciales]` | `[COMPLETAR: versiones finales]` | `./wp plugin list` |
| **Temas (`iaw-hijo`, `twentytwentyfive`)** | `[COMPLETAR: versiones]` | `[COMPLETAR: versiones]` | `./wp theme list` |

### 7.3. Comportamiento de la imagen Docker frente al volumen de WordPress

Al actualizar la etiqueta de la imagen en `docker-compose.yml` de PHP 8.3 a PHP 8.4 y recrear el contenedor, `php -v` refleja inmediatamente la nueva versión de PHP 8.4, pero `./wp core version` mantiene la versión anterior de WordPress. Esto ocurre porque el *entrypoint* de la imagen oficial de WordPress solo copia los archivos del núcleo al directorio `/var/www/html` cuando el volumen persistente está vacío; si detecta una instalación previa en el volumen, la respeta íntegramente para no sobrescribir datos ni configuraciones. Por tanto, la imagen actualiza el entorno de ejecución (PHP y sus extensiones), mientras que el núcleo de WordPress debe actualizarse explícitamente mediante WP-CLI (`./wp core update --minor`) y verificarse con `./wp core verify-checksums`.

---

## 8. Informes de acceso y auditoría de registros (Práctica 5)

### 8.1. Análisis del log de Nginx (`logs/access.log`)

Tras generar tráfico variado (peticiones automatizadas con `curl`, rutas inexistentes `404` e intentos de acceso al panel desde el equipo de mi pareja), se ha ejecutado `./scripts/informe-accesos.sh` para procesar `logs/access.log` con herramientas estándar (`awk`, `sort`, `uniq -c`) y generar el informe visual HTML en `informes/` mediante GoAccess:

* **Peticiones totales registradas:** `[COMPLETAR: total de líneas]`
* **Direcciones IP distintas:** `[COMPLETAR: nº de IPs]`
* **Códigos de respuesta más frecuentes:** `[COMPLETAR: ej. 200, 301, 302, 404]`
* **Intentos de acceso al panel (`POST /wp-login.php`):** `[COMPLETAR: nº de intentos]` (IP principal origen: `[COMPLETAR: IP]`)

**Interpretación de códigos HTTP en el login:** En el registro de Nginx, una petición `POST /wp-login.php` con código de respuesta **`200`** indica un **intento de inicio de sesión fallido** (el servidor procesa el envío y vuelve a renderizar la página del formulario de acceso), mientras que una respuesta **`302`** indica una **autenticación exitosa** (redirige al usuario al panel `/wp-admin/`).

### 8.2. Comparativa entre Nginx y Simple History

Para realizar una auditoría de seguridad y actividad completa es necesario combinar ambas fuentes de registro, ya que operan en capas distintas:

* **Registro de Nginx (`logs/access.log`):** Actúa a nivel de servidor web/HTTP. Permite conocer **qué dirección IP** realizó la petición, **en qué momento**, **qué URL o recurso** solicitó, con qué **User-Agent** y qué **código HTTP** devolvió el servidor (detectando barridos de URLs, errores `404` o fuerza bruta sobre `/wp-login.php`), pero desconoce qué usuario interno de WordPress hay detrás de la sesión.
* **Plugin Simple History:** Actúa a nivel de aplicación dentro de WordPress. Permite auditar **qué usuario concreto** del CMS intentó iniciar sesión (incluyendo intentos fallidos con nombre de usuario) y **qué acciones internas realizó** (actualización de plugins con versión anterior y nueva, edición de entradas, cambios de ajustes, etc.), información que no queda reflejada en los logs de acceso de Nginx.

