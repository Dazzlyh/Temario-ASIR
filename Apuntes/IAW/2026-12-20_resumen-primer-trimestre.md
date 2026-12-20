---
asignatura: Implantación de Aplicaciones Web (IAW)
fecha: 2026-12-20
tema: Resumen del primer trimestre (arquitectura web cliente-servidor, MVC, XAMPP y PHP básico, CMS y WordPress), con formato de examen y fallos del simulacro
fuente: las 7 notas de clase de IAW del 14/09 al 23/11 (transcripciones y el simulacro con Kahoot y caso práctico); lo explicado en la clase del 30/11 no está en este resumen
---
# IAW · Resumen del primer trimestre

> Profesor: Jairo Bahillo Calvo · Notas de origen: [presentación 14/09](2026-09-14_clase1-presentacion.md) · [arquitecturas 21/09](2026-09-21_clase2-arquitecturas-cliente-servidor.md) · [MVC y Actividad 1 28/09](2026-09-28_clase3-mvc-actividad1.md) · [XAMPP y PHP 05/10](2026-10-05_clase4-xampp-php-basico.md) · [CMS y WordPress 19/10](2026-10-19_clase5-cms-wordpress-instalacion.md) · [WordPress por dentro 26/10](2026-10-26_clase6-wordpress-estructura-seguridad-contenido.md) · [simulacro 23/11](2026-11-23_simulacro-examen-formato-test-practica.md)

Es el primer año que el profesor da IAW ("todavía no tengo muy claro qué quiero hacer en el examen"). Si algo no está en una nota de clase, lo digo en vez de completarlo.

## 1. Formato del examen

> [!important] Confirmado el 14/09 y el 23/11
> - **Examen final presencial, en papel y boli** (por eso hay que practicar la letra; en los folios de borrador **no se lee ni se corrige nada**). **Hay que sacar un 5 en el examen**, con independencia de la nota de las actividades.
> - **Test: 20 preguntas** (2 por tema, 10 temas), **3 puntos**, una sola respuesta correcta, **sin penalización "de momento"** (si cambia, lo avisará). Tiempo orientativo: **12-15 minutos**. El orden de A/B/C/D varía por alumno.
> - **Parte práctica: 7 puntos**, con **casos prácticos tipo cliente real** ("si la abuelita quiere una web"). Una pregunta larga como el caso del simulacro puede valer **2-3 puntos**, y calcula **40-45 minutos** para dos de este estilo (o una así más una pequeña de código).
> - **Entrarán sobre todo los últimos 5 temas** (HTML, CSS, JavaScript, PHP…), "no tanto cómo desplegarías una web o instalarías WordPress". Los **dos últimos temas del trimestre son de JavaScript** y "seguro que algo cae".
> - El 14/09 dijo que habrá un trabajo de WordPress que piensa hacer más exigente; la actividad del trimestre **no se empieza hasta que él la cambie**.
> - Entrega fuera de plazo = **0** en las actividades ("un minuto tarde es fuera de tiempo").

## 2. Temario y objetivo mínimo del curso
1. Arquitectura web y servidores · 2. Instalación de CMS · 3. Administración y adaptación de CMS · 4. HTML5 y CSS3 · 5. JavaScript (DOM, validación de formularios) · 6. PHP básico · 7. Acceso a datos · 8. Aplicaciones ofimáticas web · 9. Metodologías ágiles (Scrum, Kanban) · 10. WordPress, e-commerce y LMS.
- **Objetivo mínimo del profesor:** un formulario con validación en JavaScript que se envíe, se compruebe contra una base de datos y cargue otra página.
- Este año IAW se extiende a **3 trimestres** (el tercero coincide con las prácticas).
- Postura sobre la IA: el alumno de ASIR "sí tiene que saber programar" (el examen es en papel).

## 3. Tema 1 · Arquitectura web, cliente-servidor y MVC
- **Escritorio vs web:** el escritorio accede directo al hardware (CPU, **GPU**); la web lo tiene oculto detrás del navegador. **Ventajas de la web:** compatibilidad casi universal, mantenimiento unificado y centralizado, acceso desde cualquier sitio y dispositivo sin instalar. **Inconvenientes:** dependencia de Internet y del servidor, **no aprovecha el hardware** del equipo (ejemplo de test: editar vídeo 4K), más superficie de ataque. Estándar web: **HTML, CSS y JavaScript**.
- **Cliente-servidor (2 niveles):** el cliente (navegador) envía peticiones HTTP/HTTPS; el servidor aplica la lógica y devuelve HTML o JSON (ejemplo: el login del banco). **Reto principal: la seguridad** (datos interceptables sin HTTPS/certificados). Separar responsabilidades da aislamiento de fallos, cambios independientes y escalabilidad.
- **Arquitectura de 3 niveles:** **presentación** (navegador: HTML/CSS/JS), **lógica / negocio** (servidor de aplicaciones: Apache + PHP) y **datos** (SGBD: MariaDB/MySQL/PostgreSQL). **"El cliente nunca debe tratar directamente con la base de datos. Nunca. Grabadlo a fuego."**
- **Frontend vs backend:** el frontend es lo que corre en el cliente; el backend, en el servidor. **F12** (herramientas de desarrollador, pestaña Network) se usa en todo el curso.
- **MVC:** el **Controlador** recibe la petición HTTP, sabe quién es el usuario y pide los datos al **Modelo**; el **Modelo** consulta/valida contra la base de datos y devuelve el resultado; la **Vista** genera la página que ve el usuario (bienvenida o error). Flujo: **controlador → modelo → controlador → vista**.

### Protocolos y puertos (casi seguro una pregunta de test)
| Protocolo | Puerto | Para qué |
|---|---|---|
| **HTTP** | 80 | Web sin cifrar |
| **HTTPS** | **443** | Web cifrada (la respuesta a "qué cifra los datos entre cliente y servidor") |
| **FTP** | **21** | Subir archivos al servidor |
| **FTPS / SFTP** | (el profesor lo asoció al **22**, SSH) | Variante segura |
| **SMTP** | **587** | Correo saliente con autenticación (caso del simulacro) |
| **DNS** | 53 | Resolución de nombres |

## 4. Tema 1-2 · Servidor local: XAMPP, Apache y PHP
- **XAMPP/WAMP:** instala de golpe **Apache + MariaDB/MySQL + PHP + phpMyAdmin (+ FileZilla)**. Carpeta clave: **`htdocs`** (todos los sitios). En Windows, el **Control de Cuentas de Usuario (UAC)** puede dar errores. Conviene **clonar una copia limpia** de la máquina virtual antes de tocar nada.
- **Apache** solo sirve **contenido estático**; lo dinámico lo da JavaScript en el cliente o PHP en el servidor combinado con la base de datos. Alternativa: **Nginx**. Configuración: `httpd.conf` (módulos, puertos); en un hosting real se toca más **`php.ini`** (límite de subida de ficheros). En local: `localhost` o `127.0.0.1` (si no hay servidor arrancado, no devuelve nada).
- **PHP incrustado en HTML:** el código va entre `<?php ... ?>` y **lo que llega al navegador es HTML puro**, nunca PHP (se comprueba con F12). Ejemplo: `echo $_SERVER['SERVER_NAME'];`.
> [!warning] Trampa de examen/práctica
> Si guardas un fichero con PHP como **`.html`** en `htdocs`, el servidor **no lo ejecuta** y lo sirve como página estática (el código se ve literalmente). Hay que guardarlo como **`.php`**. El profesor dijo que **revisará la redacción de esta pregunta** antes del examen real.
- Frameworks PHP citados: **Laravel** (el más usado), Symfony.

## 5. Tema 2-3 · CMS y WordPress
### 5.1 Panorama de CMS
| CMS | Tipo | Valoración del profesor |
|---|---|---|
| **WordPress** | Genérico, código abierto | El dominante |
| **Joomla** / **Drupal** | Genéricos | En declive; Drupal "muy técnico" y poco visto |
| **Moodle** | **LMS** (Learning Management System) | El estándar para cursos y centros educativos |
| **WooCommerce** | **Plugin** de WordPress para comercio electrónico | Junto con **Shopify** (SaaS), de lo que más predomina |
- **"Codeless"** = permite crear contenido sin programar (editores visuales). **CMS headless** = no sirve plantillas HTML; entrega los datos **por API** para que otro frontend los consuma.
- **Licencias:** **propietaria** (se compra, normalmente prohibido modificar), **GPL** (se puede modificar y distribuir: WordPress, Joomla, Drupal), **SaaS** (suscripción, el proveedor mantiene todo: Shopify) y **MIT** (permisiva).

### 5.2 Requisitos e instalación (en local con XAMPP)
- **Requisitos recomendados:** **PHP 8.3 o superior** y **MySQL 8 o MariaDB 11 o superior**. WordPress **necesita ambos**: **PHP es la lógica; la base de datos, el contenido.**
- **Orden:** descargar WordPress de **wordpress.org** (nunca de pago) → descomprimir en `htdocs/wordpress` → **crear la base de datos vacía en phpMyAdmin antes de lanzar el instalador** (WordPress crea las tablas) → `localhost/wordpress` abre `wp-admin/setup-config.php`.
> [!warning] Trampa de la carpeta doble
> Al descomprimir el ZIP aparece una carpeta `wordpress/` dentro de otra: hay que **mover el contenido a la raíz del proyecto** para que `index.php` quede donde se espera. "Las rutas son fundamentales en cualquier despliegue."
- **Datos del instalador:** base de datos `IAW`, usuario `root`, contraseña **vacía** (solo válido en local para pruebas), servidor `localhost`, prefijo `wp_`. Si la base de datos no existe, falla ("sin base de datos, no hay instalación").
- **Pantalla del sitio:** título, usuario **que no sea `admin`**, contraseña robusta, correo, y la casilla "no indexar" (útil mientras se monta, **pero hay que desmarcarla al publicar**).
- **Buena práctica:** nunca probar plugins o plantillas nuevos en **producción**; usa un entorno local o de pruebas. Con un hosting normal, WordPress se instala con un clic.

### 5.3 Estructura de carpetas
| Carpeta / fichero | Qué contiene |
|---|---|
| `wp-admin/` | Panel de administración (núcleo) |
| `wp-includes/` | **Núcleo**: funciones y librerías; no se toca |
| **`wp-content/`** | **Tu parte**: `themes/`, `plugins/`, `languages/` y lo que subes |
| `index.php` | Punto de entrada |
| **`wp-config.php`** | Conexión a la BD (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`), prefijo de tablas (`$table_prefix`), claves de seguridad (*salts*) y `WP_DEBUG`. **Datos en texto plano** |
| `.htaccess` | Reglas de Apache (útil para bloquear accesos) |
- Plugins que vienen de serie: **Akismet** (antispam) y **Hello Dolly**. Cada plugin completo trae un `readme.txt`: documenta siempre tus proyectos.

### 5.4 Seguridad básica (medidas del profesor, con su peso real)
1. **Cambiar el prefijo `wp_`**: "un 1 % más de seguridad"; con una inyección SQL el atacante sabe cómo se llaman las tablas.
2. **No dejar un usuario `admin`** (es el primero que se prueba).
3. **`.htaccess`** para bloquear accesos si no puedes parchear una versión vulnerable.
4. Plugins de **limitación de intentos de inicio de sesión** y **doble factor** (repaso de la clase anterior en el Kahoot, ver 7).
5. **`root` sin contraseña** solo en local.
- **Recuperar el acceso** (demo): phpMyAdmin → base `IAW` → tabla **`wp_users`** → columna `user_pass` → función **MD5** + contraseña en claro. **Matiz:** MD5 es un **hash, no cifrado**, y **sí se puede revertir** con tablas precomputadas; no es seguro.
- Una **inyección SQL** (`UPDATE` sobre `wp_users`) permitiría cambiar la contraseña de cualquiera.

### 5.5 Contenido
- **Entradas (posts)** (noticias del blog, por fecha) frente a **páginas** (contenido estático: FAQ, privacidad, "Sobre nosotros"). **Landing page** = página de entrada de una web; hoy suele ser una **página**. **Todo (entradas y páginas) se guarda en la misma tabla `wp_posts`**; `post_type` distingue post de page y `post_status` el estado (`SELECT ID, post_title, post_status, post_type FROM wp_posts;`).
- **Categorías vs etiquetas (pregunta de examen del año pasado):**

| | **Categoría** | **Etiqueta** |
|---|---|---|
| Estructura | **Jerárquica** (padre y subcategorías) | **Plana** |
| Función | Grandes grupos ("de qué trata"), menú desplegable | Palabras clave buscables ("camiseta verde") |
| Cantidad | 1, como mucho 2 | 10-13 por producto |
- **Gutenberg:** editor de **bloques**. **Elementor:** constructor visual (plugin). **Imágenes:** no enlazar por URL externa, cuidado con los derechos de autor, rellenar siempre **`alt`** (SEO). **SEO:** posicionamiento orgánico (Yoast SEO). Una web sin blog es estática y el SEO baja. **BuiltWith** dice con qué tecnología está hecha una web.
- **Plantillas** (Envato Market) y **plugins** (WooCommerce + PayPal/Stripe, SEO, formularios, seguridad).

## 6. Qué puede aparecer como caso práctico (simulacro: la academia de notas)
Enunciado: una academia guarda las notas en MariaDB y las consulta con un programa de escritorio en Secretaría; quiere que cada alumno las vea desde el móvil. Preguntas y respuestas dadas en clase:
| Pregunta | Respuesta |
|---|---|
| 2 ventajas y 1 desventaja de pasar a web | Acceso desde cualquier sitio y dispositivo sin instalar; mantenimiento centralizado. **Desventaja:** dependencia de Internet/servidor y mayor riesgo de seguridad |
| 3 niveles | **Presentación** (navegador: HTML/CSS/JS), **lógica** (Apache + PHP), **datos** (MariaDB) |
| MVC en "Ver mis notas" | **Controlador:** recibe la petición, identifica al alumno por la sesión y pide sus datos; **Modelo:** consulta las notas; **Vista:** genera la página final |
| Protocolos y puertos | Consultar cifrado → **HTTPS 443**; subir archivos → **FTP 21** (FTP seguro, 22); correo autenticado → **SMTP 587** |

## 7. Trampas y fallos del simulacro (23/11)
- **Kahoot:** HTTPS cifra; el **Controlador** encauza las peticiones; el reto del cliente-servidor es la **seguridad**; la web **no aprovecha la GPU** (vídeo 4K); subir archivos = **FTP 21**; PHP en `.html` = **no se ejecuta**; el fichero de configuración es **`wp-config.php`** (por descarte: MySQL es una base de datos y PHP un lenguaje); *codeless* = sin programar; **headless** = por API; **permalink** = enlace permanente a una entrada, página o archivo.
- **Roles de WordPress (solo aparecen en este Kahoot, no tengo una clase que los explique):** **Colaborador** escribe pero un editor revisa antes de publicar; **Autor** puede publicarse a sí mismo; **Suscriptor** solo lee. Es lo único que consta.
- **Trampas conceptuales:** el cliente nunca habla directamente con la base de datos; hay que crear la BD **antes** del instalador; la carpeta doble de WordPress; `.html` en vez de `.php`; MD5 no es cifrado; categorías y etiquetas no son lo mismo.

## 8. Pendiente y sin confirmar
- **Pregunta del test de PHP en `.html`:** el profesor la revisará antes del examen final.
- **Por qué no salen los menús al activar un tema por defecto:** la causa no quedó clara en el audio (sin confirmar; probablemente el tema nuevo no tiene asignadas las ubicaciones de menú).
- **Segundo caso práctico ("la asociación de vecinos"):** se mencionó, pero no se recibió ni se resolvió; el profesor dijo que lo subiría al foro.
- **Padlet con los enunciados** del simulacro: no recibido; el contenido viene de lo que leyó en voz alta.
- **`WP_DEBUG`:** el profesor dijo que lo vería al final de la clase del 26/10 y no llegó a hacerlo.
- **Fecha de la siguiente sesión** de JavaScript: sin confirmar en estas notas. **Roles de WordPress y permalinks:** no consta clase propia en el repositorio; repásalos con el temario oficial.
