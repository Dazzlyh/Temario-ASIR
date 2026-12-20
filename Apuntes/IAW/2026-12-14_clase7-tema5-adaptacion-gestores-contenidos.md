---
asignatura: Instalación y Administración de Aplicaciones Web (IAW)
fecha: 2026-12-14
tema: "Tema 5, sesión 1 (primera clase del 2.º trimestre): qué se puede adaptar en WordPress (visual, contenido, funcional), cómo elegir temas y plugins, copia de seguridad y migración, dónde está cada cosa, robots.txt, y laboratorio de bloqueo de IP en .htaccess; avisos de la actividad del 21/12"
fuente: transcripción de la clase (~52 min, profesor Jairo Bahillo Calvo). Sin PDF. El audio sale con muchos errores de transcripción; lo dudoso está marcado.
---
# IAW · 14/12 · Tema 5 (sesión 1): adaptación de gestores de contenidos

> Anterior: [Simulacro 23/11](2026-11-23_simulacro-examen-formato-test-practica.md) · Profesor: Jairo Bahillo Calvo · La clase se renombró en el aula a "Tema 5 · Adaptación de gestores de contenidos · sesión 1".

> [!important] Lo que hay que apuntar hoy
> - **Actividad de IAW: entrega el 21/12.** Es corta y se evalúa sobre **WordPress**. **No instales WordPress sobre una máquina virtual de VirtualBox**: el profesor lo **penalizará** (cuenta en la parte de innovación y mejora). Vale Docker, AWS, Oracle Cloud, contenedores o cualquier plataforma en la nube.
> - El **14/12 fue el último día** de la **2.ª entrega del proyecto intermodular** (cualquier director).
> - Sin más prácticas hasta después de Navidad, según el profesor (pidió que lo confirmaran). Entregarla antes del 21 le deja corregir antes; si no, la nota llega tarde.

## 1. Formato de la actividad (aclaraciones del profesor)
- **~14 páginas** en total; **portada, índice y bibliografía no cuentan**. Salen unos **12 pantallazos**, más las respuestas a las preguntas.
- **Cada pantallazo se comenta en 2-3 líneas muy básicas**: por ejemplo, de la captura de la base de datos con sus tablas en phpMyAdmin, qué prefijo de tablas has puesto y por qué.
- **Quita los enunciados y la tabla de criterios.** Pon un título por parte (p. ej. "Parte 1: instalación del gestor de contenidos") con estilos de título de Word (te sirven para el índice automático) y, debajo, las capturas.
- Comprime si hace falta, pero que **las imágenes se vean**.
- El entorno da igual (local, Docker, AWS...): lo que importa es que lo evalúa sobre un WordPress.

## 2. Qué se puede adaptar en WordPress
| Tipo | Qué es | Ejemplos |
|---|---|---|
| **Visual** | El **tema**: elegirlo, personalizarlo o crearlo a medida | Colores de cabecera, tipografías, paleta, cabecera y pie |
| **Contenido** | Entradas, páginas, medios | Noticias, páginas corporativas |
| **Funcional** | **Plugins** y código (`functions.php`, `.htaccess`) | Pasarela de pago, tienda online (WooCommerce), membresías, formularios, copias, editor de texto |
- **Pregunta tipo test posible:** "¿Un plugin de doble factor de autenticación qué es?" → **funcional, de seguridad** (no de rendimiento ni de diseño). Para diseño se citó **Elementor**.
- **Ejemplo del caso de marketing (pregunta de examen probable):** formulario de contacto, otro color de cabecera y enlace al portal corporativo en el pie. Se hace así:

| Petición | Dónde se hace |
|---|---|
| **Formulario de contacto** | **Plugin** (el más conocido: **Contact Form 7**) |
| **Color de la cabecera** | **Tema**: el personalizador, si el tema lo trae, o el **CSS** (en el CSS está el color, como en cualquier web) |
| **Enlace del portal en el pie** | **Código del tema** (el pie, `footer`) |
- Cuidado con las **licencias**: algunos temas de pago **prohíben quitar o cambiar los créditos** del pie.
- **Dónde se ve el CSS que aplica:** con el inspector del navegador se ve que el tema carga los estilos desde la carpeta del propio WordPress (`wp-includes`/`wp-content`).

## 3. Cómo elegir temas y plugins (criterios del profesor)
- **Tema:**
  1. **Responsive** (tablet, portátil, pantalla 16:9...). El profesor dijo que **se enfadará** con webs que no lo sean en el proyecto.
  2. **Formularios seguros y validados**, que lleguen al correo de la empresa (aunque sea ficticio).
  3. **Rendimiento:** un tema espectacular que carga todo de golpe es inútil comercialmente. Debe cargar las partes según se baja (*lazy loading*). Su ejemplo: una landing generada con IA que se comía toda la RAM.
  4. **Soporte y actualizaciones largos**, de **empresas conocidas**: si el tema pierde soporte y no sabes programar, te quedas sin arreglo (como con Windows 10 o con PHP).
- **Plugins:** instálalos solo desde **repositorios oficiales**. Cuidado con las versiones y actualizaciones (un plugin puede romper la web). Evita los **no oficiales** (de redes sociales, "SEO que cuesta 300 €"), salvo que lo haya desarrollado una empresa a la que lo pagaste. La **reputación** (valoraciones) ayuda, pero **se puede falsear** (ejemplo: una app con ~20 000 valoraciones positivas que enviaba datos donde no debía).

## 4. Copias, entornos de prueba y migración
- **Antes de cualquier cambio:** planificar, hacer **copia de seguridad** y trabajar sobre un **entorno de desarrollo/pruebas** (local, Docker o un subdominio de pruebas). Actualizar en producción obliga a poner la web **en mantenimiento**: una tienda en mantenimiento **no vende**.
- **Copia de seguridad de WordPress = 2 partes** (pregunta de examen probable): la **base de datos** (exportar las tablas) y los **ficheros** (carpetas: sobre todo `wp-content`, donde están temas, plugins y subidas). Si solo pudieras copiar **una carpeta**: **`wp-content`** (el profesor lo comentó, matizando que también hace falta `wp-config.php`).
- **Migrar de local a hosting** (exportar BD, importarla, subir carpetas) **falla casi siempre en 2 sitios**:
  - **Rutas/URL** guardadas en la BD (hay que adaptarlas).
  - **Conexión a la base de datos:** el hosting puede no usar `localhost`, tener **otra IP o puerto** (el local es 3306) y **otra contraseña** distinta (no pongas `1234` en producción).
- Se puede usar un **plugin de exportación/backup** y migración. Criterios para fiarte: **gratuito o de pago conocido**, **actualizaciones recientes**, **millones de instalaciones activas** (se citó ~5 millones), compatible con tu versión de WordPress y PHP, **buena documentación**.
- **Documenta todo** lo que cambias (rutas, IP de la BD...), "no hace falta escribir el Quijote".

## 5. Dónde está cada cosa
- **Base de datos:** MySQL/MariaDB (en un hosting los datos de conexión vienen visibles; en AWS hay que montarlos tú).
- **Ficheros:** en el servidor web, en `/var/www/html/` (en la máquina de la clase, carpeta `wordpress`).
- **`.htaccess`:** fichero **oculto** (el punto delante). Muy importante: **redirecciones, bloqueos de IP y configuración de caché**.
- **`wp-config.php`:** configuración: **prefijo de tablas, límite de memoria, lo que se puede subir, modo depuración** (y las credenciales de la BD).
- **`index.php`:** no es un `index.php` "de principiante": funciona de forma **modular**, llamando a otros ficheros.
- **`wp-content/`:** **plugins**, **temas** y subidas. Dentro de un tema: plantillas con **header y footer**, y **CSS**. `functions.php` también existe, pero se explicó como menos importante para el examen.
- **Orden de importancia para el examen, según el profesor:** `wp-config.php` y `.htaccess` (los 2 "bastante importantes").

## 6. `robots.txt`, sitemap y rutas
- **`robots.txt`:** **petición** a los buscadores para que **no indexen** la web; no es obligatorio para ellos ("hacen lo que les da la gana"). Es importante **mientras montas la web**.
- En WordPress se controla en **Ajustes → Lectura → Visibilidad para los motores de búsqueda** (te avisa con un mensaje). Hay que quitarlo al publicar.
- **Sitemap XML:** WordPress genera un mapa del sitio con las páginas y categorías (la transcripción lo llama "sistema XML"; es una inferencia razonable).
- **Recomendación de seguridad:** cambiar u ocultar la ruta **`/wp-admin`** (con un plugin), porque es la que todo el mundo conoce; con usuario `admin` y contraseña `1234` sería un desastre.
- WordPress pide **actualizaciones constantemente** (plugins y temas), incluso de un tema instalado hace un mes.

## 7. Laboratorio: bloquear una IP en `.htaccess`
1. **Haz primero una copia del `.htaccess`** (por si lo rompes).
2. Edita el fichero. Escribe tu regla **fuera del bloque `# BEGIN WordPress` ... `# END WordPress`**: WordPress **regenera ese bloque** al guardar los **enlaces permanentes** y te borraría los cambios.
3. Sintaxis (la transcripción es confusa; lo siguiente es una **inferencia razonable**, de Apache 2.4, no lo dictó el profesor): una regla `Require not ip` dentro de `<RequireAll>`, con `Require all granted`.
```apache
<RequireAll>
    Require all granted
    Require not ip 127.0.0.1
</RequireAll>
```
4. Guarda y recarga la web: sale un **error de acceso denegado** (el profesor dijo "error interno"; sin confirmar el código exacto). Al quitar la línea, vuelve a funcionar.
- **Rango de IPs:** se usa **notación CIDR** (red + máscara), como en DNS, por ejemplo `192.168.0.0/24`. El profesor lo consultó a una IA y no lo probó en clase (sin verificar).
- **Varias IPs:** el profesor dijo que **separadas por espacio** (un alumno recordaba la coma; **sin confirmar**, comprobar con la documentación de Apache).
- **Truco:** pon **tu IP en segundo lugar** y la que quieras bloquear después, para saber si te bloqueas.
- En un ataque de denegación de servicio se bloquean IPs o patrones por bloques, aunque en la práctica se automatiza.

## 8. Avisos de contenido y calendario
- **Visto hasta ahora en el temario** (según su lista): instalación, configuración de PHP, contenido, **Tema 4: usuarios, roles y plugins** (instalar doble factor) y ahora adaptación. **Los 3 últimos temas del curso son de JavaScript**, el último de **acceso a datos con JavaScript**; quiere llegar pronto a ellos.
- **Git** (repositorio, `push`, `pull`, ramas, `merge`): otro profesor lo da en CI/CD; si en **abril** no se ha dado, dedicará una o dos sesiones a lo básico.
- **Posible sesión de Terraform/laboratorios en la nube**, sin fecha y sin confirmar.
- Próxima clase: sigue el **Tema 5**.

## Pendiente y sin confirmar
- Sintaxis exacta del bloqueo (`Require not ip`) y separador de varias IPs.
- Código de error exacto al bloquearte.
- Qué entra del Tema 5 en el examen: el profesor dijo que "no sabe muy bien cómo planteará" las preguntas, pero que las de qué tipo de modificación es cada cambio y qué define `wp-config`/`.htaccess` son candidatas.
- La presentación del Tema 5 la subirá más tarde; no recibida.
