---
asignatura: Administración de Sistemas Operativos (ASO)
fecha: 2026-11-23
tema: "Clase-simulacro: formato del examen final, Kahoot/test de 18 preguntas de repaso (Linux básico + scripting) y 3 tipos de ejercicio de scripting con corrección en directo"
fuente: transcripción de la clase (1 h, profesor Jairo Bahillo Calvo). Sin documento/PDF adjunto — Dani confirma "no hay documento"; todo el contenido se reconstruye de la transcripción.
---
# ASO · 23/11 · Simulacro: formato del examen y práctica de scripting

> Anterior: [Parámetros/argumentos, repasos y redirecciones (26/10)](2026-10-26_parametros-argumentos-redirecciones.md) · Profesor: Jairo Bahillo Calvo

Clase pensada como un simulacro de 1 hora: un test tipo Kahoot de repaso (18 preguntas, Linux básico + scripting) y, después, 3 ejercicios de scripting resueltos en directo que representan los 3 tipos de pregunta que pueden caer en el examen final.

> [!important] Lo imprescindible — estructura del examen final (confirmado por el profesor)
> - **20 preguntas tipo test** (2 por tema, 10 temas) — **no hay penalización por fallar** ("no resta").
> - **Parte práctica: 7 puntos.** De esos 7, **entre 4,5 y 5,5 puntos son de scripting** (la parte con más peso con diferencia); el resto (1,5-2,5 puntos) sale de **SSH, automatización de tareas (cron), particiones de disco o un servidor Samba** — "a unos les caerá una cosa y a otros otra" (se reparte al azar entre estudiantes, aún no vistos en clase, se verán en el 2.º trimestre).
> - **3 tipos de ejercicio de scripting posibles en el examen** (los tres se practicaron hoy, ver abajo): (1) escribir un script sencillo desde cero, (2) refactorizar un script que funciona pero está mal escrito, (3) encontrar errores en un script ya dado. El profesor considera el tercero **el más "de administrador de sistemas"** (usa rutas, variables de sistema, `cron`, copias recursivas, permisos y redirección a un log) y el más importante de los tres.
> - **Si el examen trae un ejercicio de "encontrar errores", el profesor SÍ dirá cuántos hay que encontrar** (lo dice explícitamente: el año pasado no lo dijo y "dio muchos problemas").
> - Solo se ha visto `if` como estructura de control; quedan por ver `for`, `while` y `switch` en el 2.º trimestre, que empieza el lunes siguiente retomando scripting.
> - El profesor anima a usar una IA para generarse ejercicios propios (pedirle una tanda sin que dé las soluciones, "hasta que la hartéis") como la forma más eficiente de practicar; dice que él mismo genera así buena parte de los ejercicios que trae a clase.

## Test de repaso (18 preguntas, estilo Kahoot) — puntos a recordar

| Pregunta | Qué se preguntaba | Aclaración del profesor |
|---|---|---|
| Permisos `754` | Interpretar un `chmod` en grupos de 3 dígitos | **7**=rwx, **5**=r-x, **4**=r--. Cuidado con contar los dígitos en bloques de 3, no de corrido |
| `chown` | Qué hace el comando | Cambia el **propietario**; con `usuario:grupo` cambias también el grupo. No es para dar permisos (eso es `chmod`) |
| Arch Linux | Pregunta "pura de temario" no vista en clase | El profesor admite que no la ha explicado; comenta que Arch es una distro potente pero complicada de gestionar para el día a día |
| Tabla de rutas | Comando para verla | `ip route` (herramienta moderna); **`route`/`ifconfig` son antiguos** y requieren instalar el paquete `net-tools` aparte |
| Estados de un proceso | Proceso terminado cuyo padre no ha limpiado su entrada en la tabla de procesos | Es un **proceso zombi** |
| Arranque de Linux | Orden correcto | **BIOS → GRUB (bootloader) → kernel → `systemd`** (el bootloader decide qué SO/distro arranca; GRUB nunca va antes de la BIOS) |
| `systemctl enable` vs `start` | Qué hace cada uno | **`enable` activa el arranque automático en el próximo inicio del sistema, pero NO arranca el servicio ahora**; para eso hace falta `start`. Hay que usar los dos si quieres que SSH arranque ya y siga arrancando solo |
| Asignar vs usar una variable | Sintaxis con/sin `$` | Al **crear/asignar** la variable va **sin `$`** (`ciudad=Madrid`); al **usarla** sí lleva `$` (`echo $ciudad`) |
| Comillas simples vs dobles | `ciudad=Madrid; echo 'Vivo en ciudad'` | Con **comillas simples no se sustituyen las variables** ni dentro del texto (imprime literalmente `ciudad`, no el valor Madrid) — "la trampa" de la pregunta |
| Aritmética `$(( ))` | Qué devuelve `$((17 % 5))` | El **módulo/resto**: `17 % 5` = resto de la división entera, no el cociente |
| `$0`, `$1`, `$#`… con un script llamado con `"Hola" "qué tal"` | Cuántos parámetros hay | Con las comillas agrupando "qué tal" en uno solo, son **2 parámetros** (no 3): `$1`="Hola", `$2`="qué tal" |
| Comprobar que una ruta existe y es un directorio | Qué flag de `test`/`[ ]` usar | **`-d`** (no `-f`, que es para ficheros; no `-x`, que es permiso de ejecución) |

> [!note] El profesor repite varias veces que, en una pregunta de test de "qué hace esta línea", solo vale la **respuesta literal y exacta** (p. ej. el resultado numérico concreto), no una descripción genérica — coherente con lo ya apuntado el 26/10.

## Los 3 tipos de ejercicio de scripting (con corrección en directo)

### 1. Escribir un script desde cero — `memoria.sh`

Enunciado: recibe 2 parámetros (memoria total en MB, memoria usada en MB). Si no recibe exactamente 2 parámetros, muestra un error con el modo de uso. Si los recibe, muestra memoria total, usada, libre y el porcentaje usado; si el porcentaje usado es ≥ 90, avisa de que "la memoria está casi llena y el sistema empezará a usar swap"; si no, dice que la memoria está correcta.

```bash
#!/bin/bash
if [ $# -ne 2 ]; then
    echo "Necesito 2 parámetros y uso: $0 total usada"
    exit
fi

total=$1
usada=$2
libre=$((total - usada))
porcentaje=$((usada * 100 / total))

echo "Datos de memoria: total $total, usada $usada"
echo "Porcentaje usado: $porcentaje%"

if [ $porcentaje -ge 90 ]; then
    echo "Memoria casi llena, el sistema empezará a usar swap"
else
    echo "Memoria correcta"
fi
```

- El profesor valora el ejercicio como **dificultad media-baja para un examen escrito sin ordenador**: solo usa un `if` con otro `if` anidado dentro (para el aviso del 90%, que solo se comprueba si ya se ha entrado en la rama de "sí hay 2 parámetros").
- Remarca el método para encarar cualquier enunciado: **"desgranar" el enunciado en tareítas pequeñas** (primero valida parámetros, luego guarda variables, luego calcula, luego muestra) en vez de intentar escribirlo todo de golpe.
- *Los números concretos de la demo en directo (4096 MB, 1096 MB...) salieron confusos y contradictorios en la transcripción (posibles errores de transcripción automática); no se puede dar por buena la aritmética exacta que mostró en pantalla. La lógica del script (validación → cálculo → aviso al 90%) sí queda clara y confirmada.*

### 2. Encontrar errores en un script ya dado — copia de seguridad con 4 fallos

Enunciado del script con errores: debe copiar la carpeta `proyecto` dentro de `respaldo/proyecto`, dejar esa carpeta con permisos `754` (propietario rwx, grupo r-x, resto r--) y guardar la fecha del respaldo en un log (`respaldo/log`) dentro de esa misma carpeta. El profesor avisa de que **tiene exactamente 4 errores** y los estudiantes deben encontrarlos.

Los 4 errores confirmados en la corrección:
1. **Falta el flag `-p` en `mkdir`** (sin él, no se puede crear una ruta con subcarpetas que no existen todavía).
2. **Falta un espacio** entre dos elementos de una misma línea (dos cosas van pegadas cuando deberían ir separadas).
3. **Error en el nombre/referencia de la variable** del directorio de respaldo (apunta a un nombre distinto del que se había definido).
4. El `chmod` (los permisos `754`) **está mal escrito/aplicado** — "el código mal" según el resumen final del profesor; el detalle exacto de qué estaba mal en esa línea no quedó claro en la transcripción.

> [!important] Por qué el profesor SÍ dará el número de errores
> Lo decidió tras una mala experiencia: el año pasado no dio el número y "dio muchos problemas" (alumnos atascados media hora buscando un error que solo estaba en su cabeza, o parando antes de encontrar todos). Para este curso: **si el examen trae este tipo de ejercicio, te dirá cuántos errores hay que encontrar.**

### 3. Refactorizar un script que funciona pero está mal escrito — notas/media

Enunciado: dado un script de notas mal estructurado (sin variables con nombre, con `if`/`else` anidados de forma confusa, repitiendo el cálculo de la media varias veces), reescribirlo cumpliendo buenas prácticas: **comprobar los parámetros al principio**, usar **variables con nombre** para los argumentos, **calcular la media una sola vez** y guardarla en una variable, usar **`else` en vez de condiciones contrarias repetidas**, indentar con 4 espacios y dejar un mensaje de error claro con el modo de uso.

Reescritura hecha en clase (recibe 3 notas por argumento):

```bash
#!/bin/bash
if [ $# -lt 3 ]; then
    echo "Necesito 3 parámetros y uso: $0 nota1 nota2 nota3"
    exit
fi

nota1=$1
nota2=$2
nota3=$3
media=$(((nota1 + nota2 + nota3) / 3))

echo "Nota media: $media"

if [ $media -ge 5 ]; then
    echo "Aprobado"
else
    echo "Suspenso"
fi
```

- **Trampa de paréntesis en la media**: `$((nota1 + nota2 + nota3 / 3))` da un resultado erróneo porque las matemáticas aplican antes la división (`nota3 / 3`); hay que **envolver toda la suma en un segundo paréntesis**: `$(((nota1 + nota2 + nota3) / 3))`.
- Un compañero (Miguel Ángel) propuso una versión más reutilizable: sumar dinámicamente todas las notas recibidas y dividir entre `$#` (el número real de parámetros), para que el script sirva con cualquier cantidad de notas. El profesor lo valoró como una muy buena idea, pero para este ejercicio concreto se exige fijo a 3 parámetros.
- Comparación visual: el código "feo" original metía todo en una sola expresión gigante sin variables; el reescrito separa en pasos claros (guardar parámetros → calcular media una vez → mostrarla → decidir aprobado/suspenso), lo que el profesor usa como ejemplo de por qué "hay que escribirlo todo 25 veces y no usar variables" es mala práctica.

## Dudas y cosas sin confirmar

- Los valores numéricos exactos de la demo de `memoria.sh` (totales/usados/porcentajes mostrados en pantalla) están garbled en la transcripción y no se pueden dar por buenos; solo la lógica del script es fiable.
- El detalle exacto de qué estaba mal en la línea del `chmod 754` del ejercicio de los 4 errores no quedó claro ("el código mal"); conviene revisar el PDF/foro si el profesor lo cuelga.
- No se ha confirmado la fecha de la siguiente clase (empieza el 2.º trimestre "el lunes siguiente" retomando scripting, sin fecha exacta en la transcripción).
- Sigue sin confirmar si hay que entregar un borrador del proyecto/TFC de ASO y cuándo (mencionado de pasada en la clase del 26/10, no se volvió a tocar hoy).

## Logística y para llevar a casa

- [ ] Practicar los 3 tipos de ejercicio con scripts propios: escribir desde 0, refactorizar un script feo, y buscar errores en un script dado.
- [ ] Repasar la tabla de permisos en grupos de 3 (754 → rwx/r-x/r--) y la diferencia `ip route` vs `route`/`ifconfig` (`net-tools`).
- [ ] Repasar `systemctl enable` (arranque automático) vs `start` (arrancar ahora) — hacen falta los dos si quieres el servicio activo ya y persistente.
- [ ] Practicar la trampa de paréntesis al calcular una media con `$(( ))` (agrupar toda la suma antes de dividir).
- [ ] Pedirle a una IA tandas de ejercicios de Bash (básicos, de administrador de sistemas, con cálculos) sin que dé las soluciones, para practicar antes de corregir.
