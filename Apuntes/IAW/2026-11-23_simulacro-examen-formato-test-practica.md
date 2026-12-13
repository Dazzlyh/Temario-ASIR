---
asignatura: Instalación y Administración de Aplicaciones Web (IAW)
fecha: 2026-11-23
tema: "Simulacro de examen: estructura confirmada (20 test + 2 casos prácticos), Kahoot de repaso y un caso práctico completo (academia/notas) resuelto en directo con MVC, arquitectura de 3 capas y protocolos/puertos"
fuente: transcripción de la clase (57 min, profesor Jairo Bahillo Calvo — mismo profesor de ASO). Sin documento/PDF adjunto; el profesor comparte un Padlet en pantalla con los enunciados de los casos prácticos, pero no se ha recibido ese documento — todo el contenido viene de la transcripción.
---
# IAW · 23/11 · Simulacro: formato del examen, test de repaso y caso práctico (MVC + 3 capas)

> Anterior: [Clase 6 (26/10): WordPress por dentro (carpetas, wp-config, seguridad, categorías/etiquetas, post vs página)](2026-10-26_clase6-wordpress-estructura-seguridad-contenido.md) · Profesor: Jairo Bahillo Calvo

Clase-simulacro con el mismo profesor que ASO (primer año que da IAW, lo dice él mismo: "todavía no tengo muy claro qué quiero hacer en el examen"). Sirve de repaso de los 4 temas vistos este trimestre (MVC, instalación de WordPress) y confirma por primera vez la estructura completa del examen.

> [!important] Lo imprescindible — estructura del examen final (confirmado por el profesor)
> - **20 preguntas tipo test** (2 por tema, 10 temas), **valen 3 puntos en total**, con **una sola respuesta correcta** por pregunta.
> - **De momento no hay penalización por fallar** ("no resta"), aunque el profesor bromea con que le gustaría que la hubiera y que va a insistir en ello — **si esto cambia, lo avisará**; a día de hoy (23/11) sigue sin restar.
> - Tiempo orientativo para el bloque de test: **12-15 minutos** para las 20 preguntas (practicarlo con el simulacro de hoy da una idea real del ritmo).
> - **Parte práctica: 7 puntos**, en formato de **casos prácticos tipo cliente real** ("si la abuelita quiere una web" es la forma que tiene el profesor de describir su estilo de pregunta): un enunciado de una empresa/persona con una necesidad, y hay que aplicarle lo aprendido. Este trimestre solo se han visto 4 temas (MVC y WordPress), así que el caso práctico de hoy gira en torno a esos dos.
> - **Los 2 últimos temas del trimestre (aún por ver) son de código JavaScript** — el profesor confirma que seguro que algo de JavaScript cae en el examen final.
> - En el examen hay **folios sucios/borrador** para hacer cálculos o esquemas, pero **todo lo que se escriba ahí NO se corrige ni se lee** — solo cuenta lo que se entregue en el examen en sí.
> - Recomendación explícita (en broma, pero en serio): empezar ya a **escribir a mano/practicar la letra**, porque el examen es en papel y el año pasado hubo compañeros con letra tan mal que hubo que leérsela en voz alta para corregirla.
> - Las preguntas de test se generan de un banco (por criterio/tema) con **orden aleatorio de A/B/C/D por alumno**, para evitar copias.

## Test de repaso (Kahoot) — preguntas y respuestas

| Pregunta | Respuesta / aclaración |
|---|---|
| Qué protocolo cifra los datos entre cliente y servidor | **HTTPS** |
| MVC: qué parte recoge y encauza las peticiones del cliente | El **Controlador**: recibe la petición, pide los datos al Modelo y se los pasa a la Vista |
| Cuál es un desafío/reto del modelo cliente-servidor | La **seguridad**: los datos pueden ser interceptados si no se usa HTTPS/certificados |
| Productora que quiere editar vídeo en 4K aprovechando al máximo la tarjeta gráfica: ¿por qué no le conviene una aplicación web? | Una aplicación web **no aprovecha el hardware (GPU) del equipo** como lo haría una aplicación de escritorio nativa |
| Administrador que debe subir archivos a un servidor en texto plano: qué protocolo y puerto usar | **FTP, puerto 21** (HTTP/puerto 80 no vale porque no es para subir archivos así; SMTP es de correo; la variante segura de FTP usaría el puerto 22, asociado a SSH) |
| Cuál NO es una buena práctica de seguridad al instalar un servidor web | Repaso de contenido ya visto en Ciberseguridad; toda la clase acertó |
| Cómo se crea una base de datos en MySQL con phpMyAdmin | Contenido ya visto en 2º/otros módulos |
| Guardas una página con código PHP como `prueba.html` dentro de `htdocs` y la abres en `localhost`: ¿qué sucede? | Se sirve como **página estática**: el código PHP **no se ejecuta** (el servidor no lo interpreta porque la extensión no es `.php`). *El propio profesor dice en voz alta que va a revisar esta pregunta antes de usarla en el examen final porque no está seguro de que esté bien planteada — posible cambio futuro.* |
| Pregunta sobre ficheros de configuración (MySQL, PHP, `wp-config.php`...) | **`wp-config.php`**, por descarte: MySQL es una base de datos y PHP es un lenguaje de programación, no ficheros de configuración |
| Qué significa que un CMS sea "codeless"/sin código | Permite crear y gestionar contenido **sin programar** (editores visuales) |
| Qué significa que un CMS entregue el contenido principalmente por API | Es un **CMS headless**: no sirve plantillas HTML tradicionales, entrega los datos por API para que otro frontend los consuma |
| Qué es un firewall | Repaso básico: sistema que filtra el tráfico |
| WordPress: cuántos intentos de inicio de sesión hay que limitar con un plugin | Repaso de la clase anterior sobre plugins de seguridad y autenticación de doble factor |
| Qué es un permalink de WordPress | Un **enlace permanente** a una entrada, página o archivo del sitio |
| Roles de WordPress (repaso) | **Colaborador**: escribe pero el editor revisa cada entrada antes de publicar. **Autor**: puede publicarse a sí mismo. **Suscriptor**: no puede hacer nada, solo leer/recibir contenido |
| Activas un tema por defecto y en Apariencia no aparecen los menús: ¿por qué puede pasar? | Respuesta no quedó clara con certeza en la transcripción (el profesor comenta la respuesta pero sin confirmar la causa exacta); **sin confirmar**, probablemente relacionado con que el tema nuevo no tiene registradas/asignadas las ubicaciones de menú |

## Caso práctico resuelto en directo (estilo del bloque de 7 puntos)

**Enunciado** (Padlet, academia de notas):
> Una academia guarda las notas en una base de datos (MariaDB) y las consulta con un programa de escritorio instalado solo en el ordenador de Secretaría. Ahora quiere que cada alumno vea sus notas desde el móvil o el portátil.
> 1. Da 2 ventajas de pasar a una aplicación web en este caso, y 1 desventaja que tendrán que asumir.
> 2. En una arquitectura de 3 niveles, indica qué hay en la capa de presentación, la capa lógica y la capa de negocio.
> 3. Un alumno pulsa "Ver mis notas": explica qué hace de controlador, qué hace de modelo y qué hace de vista.
> 4. Indica protocolo y puerto para: consultar las notas de forma cifrada; que el informático suba los archivos a la web; y que la web envíe un correo autenticado avisando de una nota nueva.

**Corrección en clase:**

- **2 ventajas de la app web:** (1) cualquier alumno o profesor puede acceder desde cualquier sitio y dispositivo (móvil, PC...), sin instalar nada, al estar todo en la nube; (2) mantenimiento centralizado y más fácil de actualizar (no hay que tocar cada ordenador individualmente).
- **1 desventaja:** dependencia de la conexión a Internet y del servidor; además, al exponerse en la web aumenta el riesgo de seguridad (ataques), por lo que hacen falta medidas de protección adicionales.
- **Arquitectura de 3 capas:**
  - **Presentación:** la interfaz gráfica del usuario — el navegador del alumno, con HTML/CSS/JavaScript — que envía las peticiones.
  - **Lógica (aplicación/negocio):** el servidor de aplicaciones que procesa las solicitudes — en este caso Apache + PHP.
  - **Datos:** el sistema gestor de bases de datos donde se guardan las notas — MariaDB/MySQL/PostgreSQL.
- **MVC aplicado al botón "Ver mis notas":** el **Controlador** recibe la petición, sabe qué alumno es (sesión iniciada) y pide sus datos al **Modelo**; el **Modelo** consulta las notas en la base de datos y las devuelve en el formato que use la aplicación (puede ser un JSON, un XML, un formulario...); la **Vista** toma esos datos y genera la página web final que llega al navegador.
- **Protocolos y puertos:**
  - Consultar las notas de forma cifrada → **HTTPS, puerto 443**.
  - Subir los archivos a la web → **FTP, puerto 21** (el profesor menciona también FTP seguro por el puerto 22, asociado a SSH).
  - Enviar un correo autenticado avisando de una nota nueva → **SMTP, puerto 587**.

> [!note] Puntuación y tiempo de este tipo de ejercicio
> Una pregunta larga como esta puede valer **entre 2 y 3 puntos** de los 7 de la parte práctica, según el resto de preguntas del examen. El profesor estima **40-45 minutos** para resolver 2 preguntas de este estilo (o una así más otra más pequeña de código), dentro del tiempo total del examen.

Un segundo caso práctico (**"la asociación de vecinos"**) se mencionó pero **no se llegó a plantear ni resolver en esta clase**; el profesor dijo que lo subiría al foro como actividad de repaso más adelante. Sin contenido que documentar todavía.

## Dudas y cosas sin confirmar

- La pregunta del test sobre guardar PHP como `.html` en `htdocs`: el propio profesor advierte que la va a revisar antes de usarla en el examen final porque no está seguro de que esté bien formulada.
- La causa exacta de por qué, al activar un tema por defecto, no aparecen los menús en Apariencia no quedó clara en la transcripción.
- El enunciado completo del segundo caso práctico ("la asociación de vecinos") no se ha recibido; solo se sabe que existe y que se subirá al foro.
- El Padlet con los enunciados completos (compartido en pantalla) no se ha recibido como documento; todo el contenido de esta nota viene de lo que el profesor leyó/explicó en voz alta.

## Logística y para llevar a casa

- [ ] Practicar el ritmo de 20 preguntas test en 12-15 minutos.
- [ ] Repasar MVC (controlador/modelo/vista) y la arquitectura de 3 capas (presentación/lógica/datos) con ejemplos propios, no solo el de la academia.
- [ ] Repasar protocolos y puertos: HTTPS (443), FTP (21), SMTP (587), y la variante segura de FTP por el puerto 22 (SSH).
- [ ] Practicar escribir a mano con fluidez, ya que el examen es en papel.
- [ ] Estar atento al foro por si sube el enunciado completo del segundo caso práctico ("asociación de vecinos") y el Padlet con todos los enunciados.
- Próxima sesión: contenido nuevo de **JavaScript** (los 2 últimos temas del trimestre), fecha sin confirmar.
