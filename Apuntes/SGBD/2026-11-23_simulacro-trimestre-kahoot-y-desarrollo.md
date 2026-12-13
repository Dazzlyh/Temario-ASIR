---
asignatura: Sistemas Gestores de Bases de Datos (SGBD)
fecha: 2026-11-23
tema: "Simulacro no evaluable del primer trimestre: Kahoot de 30 preguntas (Temas 1-4) + 4 preguntas de desarrollo con corrección en directo"
fuente: transcripción de la clase (1 h 16 min) + `simulacro_primer_trimestre.pdf` (4 págs.: las 4 preguntas de desarrollo con sus tres niveles de respuesta modelo — vaga/normal/buena — y su puntuación). El Kahoot en sí (30 preguntas test) no viene en PDF aparte; se reconstruye de la corrección oral.
---
# SGBD · 23/11 · Simulacro del trimestre (Kahoot + desarrollo)

> Anterior: [Repaso del trimestre (16/11): qué entra y qué no](2026-11-16_repaso-trimestre-simulacro-que-entra-y-que-no.md) · Profesor: César Carrión

Simulacro **no evaluable**, en dos partes: un Kahoot de 30 preguntas tipo test (con corrección automática, comentada en directo) y 4 preguntas de desarrollo a mano, corregidas después leyendo las respuestas modelo de un documento que el profesor tiene preparado.

> [!important] Lo imprescindible
> - **Todas las preguntas del Kahoot (y del examen de mayo) salen literalmente de los "cajones"/Kahoots que el profesor cuelga en el foro.** Lo dice él mismo dos veces: "no he puesto ninguna pregunta nueva ni diferente, todas son de los cajones que tenéis en el foro... así será el examen". **Repasar los cajones del foro es lo más rentable que puedes hacer.**
> - **Formato de puntuación de este simulacro:** Kahoot = 30 preguntas de los 4 temas vistos (0,1 cada una sobre un bloque de 3 puntos); desarrollo = 4 preguntas, una por tema, cada una puntuable en **tres niveles: vaga (0,75), normal (1,5) o buena (2,5)**, sobre 10 en este ejercicio.
> - **Para el examen de mayo (con los 10 temas), el formato del bloque de desarrollo aún no está cerrado**: el profesor duda entre **3 preguntas (3+3+4 puntos)** o mantener **4 preguntas (2,5 cada una)**. Sin confirmar.
> - **Nunca dejes una pregunta en blanco**: "contestad siempre, porque algo siempre es mejor que nada"; ayuda además a negociar la nota si el examen sale mal. En el test no hay penalización por fallar.
> - **Qué distingue una respuesta vaga de una buena:** no es la longitud (6-7 líneas máximo) sino la **concreción**: dar la estructura exacta (nombres de los tres niveles, no solo "algo de usuarios, algo de datos"), usar los términos correctos (`SELECT`/`GRANT`/`REVOKE`, no solo "controla lo que hacen los usuarios") y **siempre poner un ejemplo concreto**. "Lo importante es demostrar que sabéis de lo que estáis hablando, no recitar de memoria."
> - Avisa explícitamente: **dos preguntas del Kahoot NO van a entrar en el examen de mayo** — la normativa de protección de datos (la puso "porque era algo rápido y tonto") y el componente de Oracle que lanza procesos programados.

## Kahoot · 30 preguntas (Temas 1-4) — corregido en directo

| # | Pregunta | Respuesta |
|---|---|---|
| 1 | Qué significan las siglas SGBD | Sistema de Gestión de Base de Datos |
| 2 | Niveles de la arquitectura ANSI/SPARC | 3 |
| 3 | Nivel ANSI/SPARC que describe la vista de los datos | Externo |
| 4 | SGBD comercial (de una lista) | *(no se lee la opción en voz alta; se contesta sin detalle)* |
| 5 | Función del DBA con los permisos de acceso | Controla y asigna los privilegios |
| 6 | Qué es una instancia de una base de datos | Un entorno operativo donde se gestiona la base de datos |
| 7 | Para qué sirve el diccionario de datos | Documentar la estructura y los metadatos de la base de datos |
| 8 | Función principal de los ficheros de log | Registrar transacciones y errores |
| 9 | Función principal de una vista | Mostrar una consulta predefinida |
| 10 | Operación DML que puede hacerse sobre una vista actualizable | INSERT |
| 11 | Instrucción para crear un nuevo usuario | `CREATE USER` |
| 12 | Comando para retirar permisos previamente otorgados | `REVOKE` |
| 13 | Qué es un rol en un SGBD | Un conjunto de permisos que se puede asignar a uno o varios usuarios |
| 14 | Función de un perfil en un SGBD | Limitar el uso de recursos por parte de los usuarios |
| 15 | Normativa que regula la protección de datos | **No va a entrar en el examen de mayo** (lo confirma el propio profesor); en España hay dos normativas relacionadas: la de servicios digitales y la Ley de Protección de Datos |
| 16 | Qué es un guion de administración | Una secuencia de comandos para automatizar tareas administrativas |
| 17 | Componente que permite lanzar procesos programados en un SGBD concreto | **Tampoco entra en mayo**; discusión confusa en clase sobre cuál es (se descartan SQL Agent y Test Manager como respuestas de otros compañeros) |
| 18 | Lenguaje específico de una base de datos concreta | Sin confirmar con certeza cuál marcó (audio confuso); no es una pregunta que vaya a repetir con ese nivel de detalle |
| 19 | Extensión de un motor concreto | **No va a preguntar algo tan concreto** en mayo |
| 20 | Tipo de trigger para actualizar el estado de un pedido tras una inserción en una tabla | `AFTER INSERT` |
| 21 | Tipo de trigger que se aplica a una vista para redirigir la actualización de una tabla | `INSTEAD OF` (en vez de actualizar) |
| 22 | Cómo se manejan las excepciones | `TRY...CATCH` (descarta `TRY...FINALLY`, que es "muy de Python/TypeScript") |
| 23 | Primer paso lógico antes de aplicar cualquier mejora de rendimiento | Medir cómo está el sistema actualmente |
| 24 | Qué se busca al identificar cuellos de botella | Detectar los componentes que limitan el rendimiento |
| 25 | Qué permite el monitor de actividad de SQL Server | Ver consultas en ejecución, bloqueos y uso de CPU (no: crear índices ni generar respaldos) |
| 26 | Qué problema busca reducir el mantenimiento periódico de los índices | La fragmentación |
| 27 | Qué muestra un plan de ejecución de una consulta | El camino que seguirá para obtener los datos |
| 28 | Objetivo principal de crear índices en una tabla | Acelerar el acceso a los datos de las consultas |
| 29 | Tipo de índice que organiza físicamente las filas de la tabla siguiendo su orden | Clúster (*clustered*) |
| 30 | Para qué se usan `EXPLAIN`/`ANALYZE` | Para ver cómo el motor piensa ejecutar una consulta y mejorarla |

> [!note] Puntuación de este bloque
> Con 27-29 aciertos de 30, el profesor dice que equivale a **entre 2,7 y 2,9-3 puntos** (de los 3 que vale el bloque test en un examen sobre 10). "Fallando 2 o 3 no se pierde mucho": es normal y esperable fallar un par.

## Parte de desarrollo · 4 preguntas (una por tema) — corrección con documento

El profesor lee, para cada pregunta, tres niveles de respuesta (vaga, normal, buena) para que se vea exactamente qué marca la diferencia. Resumen (ver el PDF para el texto completo de cada nivel):

**1. Tema 1 — Arquitectura ANSI/SPARC + una ventaja.**
- **Vaga (0,75):** solo dice "tres niveles: usuarios, datos, almacenamiento", sin nombrarlos ni dar más detalle.
- **Normal (1,5):** nombra los tres niveles (**externo, conceptual, interno**) con una frase de cada uno, y da la ventaja de forma genérica ("los usuarios trabajan sin conocer el almacenamiento").
- **Buena (2,5):** define cada nivel con precisión (externo = vistas de usuario según sus permisos; conceptual = estructura lógica global, datos y relaciones; interno = almacenamiento físico) y nombra la ventaja con su término exacto: **independencia de los datos** (se puede cambiar el almacenamiento físico sin tocar las vistas ni las aplicaciones).

**2. Tema 2 — Permisos y roles, para qué sirven, ejemplo.**
- **Vaga:** "los permisos controlan lo que hacen los usuarios; los roles organizan esos permisos", con un ejemplo genérico.
- **Normal:** permisos = operaciones que puede hacer un usuario (consultar/insertar/eliminar); rol = conjunto de permisos asignado a varios usuarios; ejemplo con un rol de consulta sobre una tabla.
- **Buena:** nombra los permisos concretos (`SELECT`/`INSERT`/`UPDATE`/`DELETE`) y los comandos para darlos/quitarlos (**`GRANT`/`REVOKE`**); define el rol como agrupación de permisos asignable a varios usuarios para simplificar la administración; ejemplo concreto (rol "Consulta" con `SELECT` sobre la tabla "Productos").

**3. Tema 3 — Script de administración, dos tareas automatizables y cómo.**
- **Vaga:** define el script de forma genérica y cita copias de seguridad y limpieza de datos, sin decir cómo.
- **Normal:** añade que se programarían con **SQL Server Agent**, la copia a diario y la limpieza mensual.
- **Buena:** detalla cada script con su instrucción concreta (**`BACKUP DATABASE`** para la copia; **`DELETE`** con condición de fecha para la limpieza), su programación con SQL Server Agent, y añade buenas prácticas: probar antes en un entorno de pruebas, registrar el resultado de cada ejecución y configurar avisos de error.
- El profesor insiste en que lo importante **no es la sintaxis exacta**, sino explicar el procedimiento con sentido: a qué tabla/acción se asocia el script y qué dispara su ejecución; "divagar vale más que dejarlo en blanco", y siempre intenta leer la respuesta "de buena fe".

**4. Tema 4 — Para qué sirve monitorizar, tres elementos a supervisar, fases del ciclo.**
- **Vaga:** "comprobar que la base de datos funciona bien"; cita CPU, memoria y disco; dice que si hay problemas se hacen cambios.
- **Normal:** detecta problemas de rendimiento; supervisa CPU, memoria y tiempos de ejecución de las consultas; describe el ciclo como recoger información, analizar, aplicar mejoras y comprobar si funcionaron.
- **Buena:** define monitorizar como "recopilar y analizar información sobre el funcionamiento para detectar problemas de rendimiento **y orientar su optimización**"; detalla los tres elementos con su propósito (CPU = consumo excesivo; memoria = uso adecuado/suficiente; consultas SQL = tiempos de ejecución, lentitud); y el ciclo en 4 fases explícitas: **recopilar información → analizar resultados → aplicar mejoras → evaluar los cambios**, remarcando que es un proceso **continuo**.

> [!note] Puntuación de este bloque
> Las 4 preguntas de desarrollo de este simulacro valían 2,5 puntos cada una (10 en total, como ejercicio aparte). El profesor estima que "casi todos" estaréis en nivel bueno, lo que en un examen real equivaldría a sacar cerca de un 10 en este bloque.

## Cómo corrige el profesor (aplicable a cualquier pregunta de desarrollo)

- No exige memorizar la sintaxis ni una redacción concreta; lo que valora es que la respuesta demuestre comprensión real y vaya acompañada de **un ejemplo concreto o una justificación**.
- Una respuesta de 6-7 líneas bien concretada vale más que una de media página genérica.
- Si detecta que entendéis el concepto aunque os equivoquéis en algún detalle o en la sintaxis exacta, **da el beneficio de la duda** e interpreta la respuesta "del lado bueno".
- En el Kahoot/test, al elegir: descartad primero las opciones absurdas (suele colar el 50% de las opciones solo con lógica); ante la duda, no sigáis patrones de letras — el profesor pone las respuestas correctas totalmente al azar, sin cuidar que haya el mismo número de "a" que de "b", etc.

## Dudas y cosas sin confirmar

- **Formato final del bloque de desarrollo en el examen de mayo:** 3 preguntas (3+3+4 puntos) o 4 preguntas (2,5 cada una); el profesor lo dice como duda propia, sin cerrarlo.
- **Preguntas 4, 17 y 18 del Kahoot** (SGBD comercial concreto, componente de Oracle para procesos programados, lenguaje específico de una BD): transcripción confusa y, además, el propio profesor adelanta que las preguntas 15, 17 y 19 no entrarán en mayo por ser demasiado concretas o anecdóticas.

## Logística y para llevar a casa

- [ ] Repasar los "cajones"/Kahoots del foro de los 10 temas: de ahí sale literalmente el examen de mayo.
- [ ] Practicar a escribir las 4 respuestas de desarrollo de este documento a mano, apuntando a nivel "buena" (ejemplo + términos concretos, 6-7 líneas).
- [ ] Próxima semana: clase corta de presentación del 2.º trimestre, sin contenido nuevo; el temario nuevo empieza la semana siguiente.
