---
asignatura: Gestión de Bases de Datos (SGBD)
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-4: arquitectura ANSI/SPARC y rol del DBA, lenguajes SQL y permisos, scripts, eventos y triggers, optimización e índices), con formato de examen y fallos del simulacro
fuente: las 11 notas de clase de SGBD del 14/09 al 23/11 (transcripciones, diapositivas, tutorías y la corrección del simulacro con documento)
---
# SGBD · Resumen del primer trimestre

> Profesor: César · Notas de origen: [presentación 14/09](2026-09-14_clase1-presentacion.md) · [Tema 1 21/09](2026-09-21_tema1-conceptos-relacional-ansi-sparc.md) · [instalación 25/09](2026-09-25_tutoria-instalacion-sgbd.md) · [cierre Tema 1 y arranque Tema 2 28/09](2026-09-28_cierre-tema1-cajon-inicio-tema2.md) · [Tema 2 05/10](2026-10-05_tema2-repaso-ddl-dml-dcl.md) · [Tema 3 19/10](2026-10-19_tema3-scripts-eventos-triggers.md) · [tutoría 23/10](2026-10-23_tutoria-repaso-temas-2-3-entrega-y-como-preguntara.md) · [Tema 4 26/10](2026-10-26_tema4-optimizacion-monitorizacion-indices.md) · [tutoría 06/11](2026-11-06_tutoria-calendario-simulacros-y-repaso-temas-3-4.md) · [repaso 16/11](2026-11-16_repaso-trimestre-simulacro-que-entra-y-que-no.md) · [simulacro 23/11](2026-11-23_simulacro-trimestre-kahoot-y-desarrollo.md)

## 1. Formato del examen y de la evaluación

> [!important] Confirmado el 23/10, 16/11 y 23/11
> - **Examen de mayo:** **test** de 25-30 preguntas (unas 3 por tema con los 10 temas, sacadas literalmente de los **"cajones"/Kahoots** que el profesor cuelga en el foro, no de los tests de la plataforma) + **2-3 preguntas de desarrollo (a lo sumo 4)**, **escritas a mano**, de **6-9 líneas**. **El formato exacto del desarrollo está sin cerrar**: 3 preguntas (3+3+4 puntos) o 4 (2,5 cada una).
> - **Simulacro del 23/11:** Kahoot de **30 preguntas** (0,1 cada una, bloque de 3 puntos) y **4 de desarrollo, una por tema**, puntuables en **tres niveles: vaga (0,75), normal (1,5) o buena (2,5)**. Con 27-29 aciertos en el test se llega a 2,7-2,9 puntos; "fallando 2 o 3 no se pierde mucho". **No hay penalización** por fallar.
> - **No se pide sintaxis de memoria.** Se valora **qué es, para qué sirve, cuándo se aplica, cómo se estructura** y **razonamiento**. Un **ejemplo siempre suma**, aunque falle un `;`. El profesor puede **darte un trigger y preguntarte qué hace**.
> - **Nunca dejes una pregunta en blanco** ("algo es mejor que nada"). La diferencia entre vaga y buena **no es la longitud** (6-7 líneas máximo) sino la **concreción**: nombrar los términos exactos, dar la estructura y un ejemplo. Interpreta tu respuesta "del lado bueno" si entiendes el concepto.
> - **Preguntas ambiguas a propósito** ("explícame qué hace este trigger y su importancia"): puedes contar todo lo que sepas. Las correctas del test están **al azar**; descarta primero las absurdas.
> - **Evaluación del módulo:** 10 test (0,5 c/u = 5 puntos) + Actividad 1 (3) + Actividad 2 (3) + Actividad 3 (4) → **solo hacen falta 10 puntos de continua**. **Nota final = continua × 50 % + examen × 50 %**; mínimo 5 en el examen. Entrega tardía: se descuenta **1 punto de la nota de la actividad** (con un correo justificando, puede no quitarse nada).

## 2. Tema 1 · Arquitectura ANSI/SPARC, SGBD y rol del DBA
- **SGBD** = el gestor que controla **varias bases de datos**, administra usuarios, lanza triggers, manipula, monitoriza y optimiza, y asegura **integridad, disponibilidad y confidencialidad**.
- **ANSI/SPARC (3 capas) — "si cae algo del Tema 1, será esto"** (saber dibujarla y explicarla):

| Capa | Qué es | Analogía (biblioteca) |
|---|---|---|
| **Externa** | Lo que ve cada usuario/aplicación (vistas, formularios, tablas según permisos) | El socio solo ve el catálogo |
| **Conceptual** | Estructura lógica global (tablas, relaciones, vistas, triggers) | El bibliotecario conoce la organización |
| **Interna** | **Dónde y cómo se guarda físicamente** (equipo, disco, ficheros, índices) | Cómo están colocados los libros |

- **Ventaja con su término exacto: independencia de los datos** (se puede cambiar el almacenamiento físico sin tocar las vistas ni las aplicaciones).
- **Cliente-servidor (2 niveles)** = lo mismo en dos capas: presentación (lo que ve el usuario) y servidor (las dos capas inferiores juntas). Respuesta igual de válida; por eso se usa DBeaver.
- **Rol del DBA** (ASIR, no desarrollador): **definición, control y manipulación de datos, optimización, seguridad y respaldo, mantenimiento**. No exige las palabras exactas: si dices optimización y seguridad, se sobreentiende el mantenimiento.
- **Transacciones: `BEGIN TRAN`, `COMMIT`, `ROLLBACK`** = o se hacen todas las operaciones o ninguna (atomicidad). Ejemplos: factura + detalle, transferencia bancaria. **El profesor lo considera "superimportante"** para mayo.
- **Puertos por defecto:** SQL Server Express 1433, Oracle (listener) 1521, MariaDB/MySQL 3306.
- **Comerciales** (Oracle, SQL Server, Access) frente a **libres** (MariaDB/MySQL, PostgreSQL): solo podría caer en test.

## 3. Tema 2 · Lenguajes SQL y permisos
### 3.1 DDL, DML y DCL
| Lenguaje | Sobre qué actúa | Comandos |
|---|---|---|
| **DDL** | **Contenedores** (bases de datos, tablas **y vistas**), no los datos | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` (vacía la tabla **y reinicia el autoincremental**; `DELETE` no lo reinicia) |
| **DML** | Los **datos** | `SELECT`, `INSERT` (también masivo), `UPDATE`, `DELETE` |
| **DCL** | **Permisos** | `CREATE USER`, `GRANT`, `REVOKE`, `SHOW GRANTS FOR`, `FLUSH PRIVILEGES` |

- Si preguntan "todo lo que sepas de DDL/DML/DCL": **enumera los comandos y pon un ejemplo**. Los tres suelen ir entrelazados en un script real.
- **`IF NOT EXISTS`** es crítico en scripts y triggers: un proceso desatendido no puede abortar si algo ya existe.
- **Riesgos del DML:** un `UPDATE` masivo (`UPDATE productos SET precio = precio * 1.05`) se revierte mal; antes, tabla temporal o historial. Si las facturas solo enlazan al producto y no guardan el precio de la venta, cambiarlo altera el pasado. `DELETE` es el menos inocuo: mejor un campo `activo`/`inactivo`.
- **Exportar a `.sql`** = una lista de `CREATE` seguida de `INSERT`.

### 3.2 Usuarios, permisos, roles y perfiles
```sql
CREATE USER usuario IDENTIFIED BY '<clave>';
GRANT SELECT ON basededatos.tabla TO usuario;          -- solo lectura
GRANT SELECT, INSERT, UPDATE ON basededatos.* TO usuario;
REVOKE ALL PRIVILEGES ON basededatos.* FROM usuario;
SHOW GRANTS FOR usuario ; FLUSH PRIVILEGES;
```
- **Permiso:** operación que se puede hacer sobre un objeto. **Rol = conjunto de permisos**, asignable a varios usuarios (mejor que dar permisos usuario por usuario). **Perfil = conjunto de recursos** (p. ej. tiempo conectado). No los confundas.
- Principio de mínimo privilegio: no entregues `sa`/root. Una app que solo muestra necesita `SELECT`; la que añade al carrito, `INSERT`.
- `AUTO_INCREMENT` (MariaDB/MySQL) frente a `IDENTITY(1,1)` (SQL Server).
- **Vistas:** muestran una consulta predefinida; una vista actualizable admite `INSERT`.

## 4. Tema 3 · Scripts, eventos y triggers (el más complejo)
- **Script / guion** = secuencia de comandos que automatiza una tarea. **Por qué existen** (lo repetirás en casi cualquier respuesta): las tareas repetitivas (copias, mantenimiento de índices, limpieza de datos) **no se improvisan a mano en la consola**, se automatizan con guiones preparados. Buenas prácticas: probar antes en un entorno de pruebas, registrar el resultado de cada ejecución y configurar avisos de error.
- **Evento** = se ejecuta **temporalizado** (a una hora). **Trigger (disparador)** = se ejecuta **cuando ocurre algo**. **Procedimiento almacenado / función** = código **guardado** que **no salta solo**; se invoca a mano o desde otro script. El trigger "queda permanentemente activo".
- **Copias con el motor en marcha pueden corromperse:** parar el motor → copiar → arrancar (`net stop`/`net start`, PowerShell `Start-Service`), o usar la herramienta del motor.
- **Estructura de un trigger (en 4 bloques; lo único que se te puede pedir):**
```sql
CREATE TRIGGER trg_pedido_insertado
ON pedidos
AFTER INSERT          -- cuándo: AFTER/BEFORE + INSERT/UPDATE/DELETE; INSTEAD OF = "en lugar de" (típico de vistas)
AS BEGIN ... END      -- qué hace (p. ej. pasar el pedido a "en proceso" o copiarlo a un histórico)
```
- Un trigger puede ir contra **tablas** (DML), **vistas** o **el sistema** (p. ej. registrar cada `GRANT`/`REVOKE` para detectar cambios no autorizados). Usos: **duplicar datos, copias, trazabilidad** (tabla de log: quién, cuándo, antes y después).
- **Excepciones:** gestionan errores en ejecución. Se controla con **`TRY ... CATCH`** (`TRY...FINALLY` "es muy de Python"). El DBA controla las de **sus scripts**, no las de la aplicación.
- **SQL dinámico:** la sentencia se recompone **en tiempo de ejecución** (`EXEC`). Idea que sí interesa: usar **parámetros** en lugar de pegar valores protege de la **inyección SQL**. **No preguntará** diferencias entre estático y dinámico ni lenguajes concretos (T-SQL, PL/SQL) ni el listado de tareas administrativas.

## 5. Tema 4 · Optimización, monitorización e índices
> [!important] La única pregunta posible del tema
> Te describe un escenario ("el sistema va lento") y tú **explicas los pasos que seguirías para encontrar el problema, físicos y lógicos**. Es razonamiento, no sintaxis (no pedirá `EXPLAIN` ni `CREATE INDEX` de memoria).

- **Ciclo de rendimiento (5 pasos):** **Comprender** (el más importante: qué significa "va lento", medir **en vacío**) → **Identificar** cuellos de botella → **Establecer** metas medibles → **Aplicar** mejoras (normalmente índices) → **Evaluar**. En el simulacro, la "buena" lo resumió en 4 fases: **recopilar → analizar → aplicar mejoras → evaluar los cambios**. **Medir → cambiar → volver a medir.**
- **Dónde mirar:** consultas y lógica (*table scans*), concurrencia (bloqueos), estructuras físicas (índices, fragmentación, temporales), recursos (CPU, caché/memoria, E/S de disco).
- **Pasos físicos:** probar con el servidor y **un solo cliente**, cambiando **una variable cada vez**; un servidor sobredimensionado no arregla un cuello en la red, el switch (100 Mb), un bucle de red, un conflicto de IP o el ancho de banda contratado.
- **Monitorización:** recopilar y analizar información del funcionamiento para detectar problemas de rendimiento **y orientar la optimización**. Elementos: **CPU** (consumo excesivo), **memoria** (uso suficiente), **consultas SQL** (tiempos de ejecución). Herramientas: Activity Monitor, Extended Events (reemplaza a SQL Profiler), Query Store, OEM (Oracle), `pg_stat_statements` (PostgreSQL), Prometheus/Grafana, Performance Monitor.
- **Plan de ejecución:** el camino que seguirá la consulta; muchos *table scans* ⇒ probablemente **falta un índice**. **`EXPLAIN`** (describe el plan, no ejecuta) y **`ANALYZE`** (recopila estadísticas) son "las dos sentencias más importantes".
- **Índices:** estructura de **punteros**, no una copia de datos. Aceleran lecturas (`WHERE`, `JOIN`, `ORDER BY`) a costa de ralentizar escrituras ("demasiados índices ralentizan"). Mejor **numéricos** y sin duplicados (un ID, no el DNI). **Clustered** (agrupado): reordena físicamente las filas, **solo 1 por tabla** (la clave primaria); **non-clustered**: varios, con punteros. El mantenimiento periódico reduce la **fragmentación**. **No borres índices sin copia de seguridad.**

## 6. Preguntas de desarrollo: qué distingue vaga, normal y buena (simulacro)
| Tema | Vaga (0,75) | Normal (1,5) | **Buena (2,5)** |
|---|---|---|---|
| **ANSI/SPARC + ventaja** | "tres niveles: usuarios, datos, almacenamiento" | Nombra externo, conceptual e interno con una frase cada uno | Define cada nivel con precisión y nombra la **independencia de los datos** |
| **Permisos y roles** | Genérico, sin comandos | Permisos = operaciones; rol = conjunto de permisos; ejemplo | `SELECT/INSERT/UPDATE/DELETE`, **`GRANT`/`REVOKE`**, rol "Consulta" con `SELECT` sobre "Productos" |
| **Script de administración** | Define y cita copia y limpieza, sin cómo | Añade programación (**SQL Server Agent**) | **`BACKUP DATABASE`**, **`DELETE` con fecha**, programación + probar antes, registrar y avisos de error |
| **Monitorización** | "comprobar que funciona bien" | Cita CPU, memoria y consultas; ciclo en 4 pasos | Define monitorizar, detalla los tres elementos con su propósito y las 4 fases |

## 7. Trampas y fallos del simulacro (23/11)
- **Test (30 preguntas):** las respuestas confirmadas incluyen 2 = **3** niveles; 3 = **externo**; 5 = el DBA **controla y asigna privilegios**; 6 = instancia: entorno operativo donde se gestiona la BD; 7 = diccionario de datos: documenta estructura y metadatos; 8 = logs: transacciones y errores; 9 = vista: consulta predefinida; 10 = **`INSERT`** (vista actualizable); 11 = **`CREATE USER`**; 12 = **`REVOKE`**; 13 = rol: conjunto de permisos; 14 = **perfil: limita recursos**; 16 = guion: secuencia de comandos para automatizar; 20 = **`AFTER INSERT`**; 21 = **`INSTEAD OF`**; 22 = **`TRY...CATCH`**; 23 = **medir primero**; 25 = Activity Monitor: consultas, bloqueos y CPU; 26 = **fragmentación**; 27 = plan de ejecución: el camino; 28 = acelerar el acceso; 29 = **clúster (clustered)**; 30 = ver cómo el motor ejecutará una consulta.
- **Preguntas que NO entran en mayo:** la **normativa de protección de datos** (15), el componente de Oracle que lanza procesos programados (17) y las demasiado concretas (19). Tampoco la definición de base de datos, el proceso de instalación ni la LOPDGDD.
- **Trampas conceptuales:** confundir rol con perfil; decir que un trigger "se invoca"; hablar de `EXPLAIN` como si ejecutara la consulta; escribir 6 líneas genéricas sin un solo ejemplo.

## 8. Pendiente y sin confirmar
- **Formato del desarrollo en mayo** (3 o 4 preguntas): sin cerrar. **Sin simulacro desde el Tema 5**: en el 3.er trimestre "se va con todo", y se repasa en las dos últimas semanas de abril.
- **Preguntas 4, 17 y 18 del Kahoot** (SGBD comercial concreto, componente de Oracle para procesos programados, lenguaje específico): la transcripción es confusa y no se confirmó cuál se marcó.
- **`EXPLAIN` en SQL Server:** el profesor dijo que "funciona con SQL Server"; es dudoso (la sintaxis es de MySQL/MariaDB/PostgreSQL; en SQL Server se usa el plan de SSMS). No lo des por cierto.
- **Cifras sueltas del audio sin verificar:** el "67 % de optimización" y el caudal garantizado "~10 %" no aparecen en las diapositivas.
- **Fechas de las Actividades 2 y 3** y notas de las entregas: confirmar en el campus.
