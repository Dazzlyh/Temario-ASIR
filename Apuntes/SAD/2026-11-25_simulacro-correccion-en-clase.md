---
asignatura: Seguridad y Alta Disponibilidad (SAD)
fecha: 2026-11-25
tema: "Corrección en clase del simulacro de los Temas 1-3: enunciado oficial (sin solucionario escrito) y solución dada en directo por el profesor"
fuente: transcripción de la clase (35 min) + enunciado oficial `SAD_Simulacro_T1-3.pdf` (4 págs.). **No hay solucionario en PDF**: la corrección se dio solo de palabra en clase, así que esta nota hace de solucionario a partir de la transcripción.
---
# SAD · 25/11 · Corrección del simulacro (Temas 1-3)

> Anterior: [Repaso del trimestre y formato del simulacro (18/11)](2026-11-18_repaso-simulacro-temas-1-2-3.md) · Profesor: Damián Sualdea Soy

El simulacro se hizo en casa (no hay transcripción de eso); esta clase es la corrección, con el profesor leyendo el enunciado y dando la respuesta en voz alta sin un solucionario escrito. Transcripción con bastantes errores de reconocimiento de voz (nombres y tecnicismos salen mal transcritos: "Sap"→SAD, "usado"→`unshadow` en la clase de Ciber del mismo bloque, etc.); donde la frase es ambigua lo dejo marcado como sin confirmar en vez de inventar.

> [!important] Lo imprescindible
> - **No puntúa**, ensayo del examen de mayo. 60 min, sin ordenador, en papel. Tres bloques sobre 10: **test (3)**, **cortas (3)**, **casos prácticos (4)**.
> - ⚠️ **El documento real del simulacro trae 12 preguntas de test, no 15** (`12 × 0,25 = 3 puntos`). El profesor empieza diciendo "son 15, se me ha colado un 12", pero al final confirma con el documento delante que **son 12** y que encajan los puntos. Probablemente confundió esto con el formato de Ciber (15 × 0,2). Fíate del documento: **12 preguntas, 0,25 cada una**.
> - **Resuelve una contradicción de la nota del 18/11:** sobre si el "original" cuenta como una de las 3 copias de la regla 3-2-1, aquí el profesor vuelve a dibujar y a decir en voz alta **"3 copias de los datos: la original y 2 secundarias"** — reafirma lo que dijo en el audio del 18/11, en contra de lo que ponía la diapositiva 14 de la Clase 10 ("el original no cuenta"). Con esto como último criterio en directo, **para examen: 3 copias = el original + 2 copias**, en 2 soportes distintos, 1 fuera. He dejado un aviso cruzado en la nota del 18/11.
> - **Casos prácticos = solo interpretar y dibujar, nunca ejecutar ni crear de cero** ("en seguridad... no creáis, solo interpretáis").
> - **Evaluación:** entregando todas las tareas la nota mínima es un 8; si además el examen va bien, puede llegar al 10. No es un examen "jugado a una carta".

## Test · 12 preguntas (0,25 cada una) — soluciones dadas en clase

| # | Respuesta | Comentario del profesor |
|---|---|---|
| 1 | c) Disponibilidad | — |
| 2 | c) Integridad | "Hemos cambiado el contenido" |
| 3 | c) Correctora | Actúa después, para reparar (restaurar copia) |
| 4 | b) Reducir o reparar el daño cuando el incidente ya ha pasado | Corrige explícitamente a un alumno que había puesto "evitar que ocurra" (esa es la **activa**, no la pasiva) |
| 5 | b) Cuanto más daño causaría perderlo o que fallara | — |
| 6 | c) Cifrado asimétrico de los datos | Es la única de tipo **lógico**; el resto (tarjeta, incendios, temperatura) es física/ambiental |
| 7 | **sin confirmar** — ver abajo | El profesor duda en voz alta entre "evitar que se sobrecalienten" y "cumplir la normativa"; la transcripción es confusa y no queda claro cuál fija como definitiva. Pregúntalo en el foro antes del examen de mayo |
| 8 | c) El sitio y los equipos (el soporte físico) | "Como es física y ambiental, se puede golpear" |
| 9 | b) Lo cambiado desde la última copia (sea del tipo que sea) | — |
| 10 | a) Lo cambiado desde la última copia completa | — |
| 11 | b) Cuántos datos puedes permitirte perder, y por tanto cada cuánto copiar | Ojo con la palabra "tarda": si la pregunta dijera eso sería RTO, no RPO |
| 12 | b) A las 2:00, de lunes a viernes | `1-5` = lunes a viernes |

> [!warning] Pregunta 7 sin cerrar
> El profesor parece acabar inclinándose por "cumplir la normativa" en un momento de la clase, pero inmediatamente dice que la vería más natural como "evitar que se sobrecalienten y fallen" (la respuesta que da el resto del temario y del repaso del 18/11). No lo des por cerrado: **repasa ambas razones y pregúntalo en el foro** antes de aprenderte una de las dos a ciegas.

## Cortas · modelos de respuesta (1 punto cada una)

**A. Tríada CID con ejemplo.**
- **Confidencialidad:** que solo la vean quienes deben; ejemplo: un servidor con HTTPS en vez de HTTP sin cifrar.
- **Integridad:** que no se modifique por el camino; ejemplo: al descargar un documento, que no te lo hayan alterado en el trayecto.
- **Disponibilidad:** que el servicio esté accesible cuando se necesita; ejemplo: la página web se ve aunque no sepas qué infraestructura hay detrás.

**B. RPO y ventana de copia.**
- **RPO:** cuántos datos te puedes permitir perder; de ahí se deduce **cada cuánto** copiar.
- **Ventana de copia:** una vez decidido el RPO, cuándo conviene hacer la copia (de madrugada, molesta menos, y tiene que caber en el tiempo disponible).
- Primero se decide el RPO, y a partir de él se trabaja la ventana de copia.

**C. Completa / incremental / diferencial, cuál restaura más rápido.**
- **Completa:** guarda todo; ocupa más, pero es **la más rápida de restaurar** (solo hace falta ella).
- Entre incremental y diferencial, la **diferencial restaura más rápido**, porque solo necesita la completa + la última diferencial; la incremental necesita la completa + todas las incrementales intermedias.

## Casos prácticos · corrección (4 × 1 punto)

**D. `crontab` de srv1.**
```
0 3 * * 0   tar -czf /copias/completa-$(date +%F).tar.gz -C /home datos
0 2 * * 1-6 rsync -a --delete /home/datos/ /copias/espejo/
```
- Línea 1: **domingo a las 3:00**, empaqueta y comprime la carpeta `datos` en un `.tar.gz` con la fecha → copia **completa**.
- Línea 2: **de lunes a sábado a las 2:00**, hace un espejo con `rsync --delete` de `/home/datos/` en `/copias/espejo/` (sincroniza, incluyendo los borrados).
- Juntas: política de **completa semanal (domingo) + espejo/sincronización diaria** el resto de la semana. La completa va el domingo porque **hay más ventana** (nadie trabaja y tarda más en hacerse); el espejo diario es más rápido y cabe de madrugada entre semana.

**E. Comprobación de la restauración con `sha256sum` y el log de `cron`.**
- Los dos hashes **coinciden** → la restauración **es íntegra** (mismo hash = mismo contenido, bit a bit).
- El log (`grep CRON`) muestra la tarea `rsync` ejecutada a las **02:00:01**: la copia programada de anoche **sí se ejecutó**, a su hora.

**F. Qué hace cada comando.**
1. `tar -czf /copias/completa.tar.gz -C /home datos` → empaqueta y comprime la carpeta `datos` en un único fichero `completa.tar.gz` (copia completa).
2. `rsync -a --delete /home/datos/ /copias/espejo/` → sincroniza `datos` en `espejo`, dejándolo como una copia exacta (lo que se borra en origen se borra también en el espejo).
3. `tar -xzf /copias/completa.tar.gz -C /home` → descomprime y extrae, restaurando los datos en `/home`.
4. `crontab -l` → lista las tareas programadas del usuario (lo que hay dentro del cron).

**G. Dibujo de la regla 3-2-1 en srv1.**
- **3 copias:** la **original** en `srv1` (`/home/datos`) + **2 copias**: el espejo (`rsync`, en otro disco/soporte local) y la completa (`tar`, guardada fuera de la oficina — nube o soporte externo).
- **2 soportes distintos:** el disco del propio servidor y, por ejemplo, un segundo disco o la nube.
- **1 fuera de la oficina:** la copia completa semanal, si se manda a la nube (o a un soporte que se saca físicamente del sitio).
- Marcar en el esquema con qué comando sale cada flecha: `tar` para la completa, `rsync` para el espejo.

## Dudas y cosas sin confirmar

- **Pregunta 7 del test** (qué sirve "sobre todo" el control de temperatura y humedad): sin cerrar, ver aviso arriba.
- **MTTR y MTTD:** el profesor pide revisar si estos términos están en los apuntes del repo (parece que no se ha confirmado si entran en el simulacro/examen); de momento no hay nota específica sobre ellos — pendiente de contrastar con PDFs si llegan.
- **Regla 3-2-1, "el original cuenta o no":** fijado por esta clase a favor de "sí cuenta" (ver aviso arriba), pero sigue siendo una fuente (diapositiva 14 de la Clase 10) que dice lo contrario — si puedes, pregúntalo en el foro para tener la palabra final por escrito.

## Logística y para llevar a casa

- [ ] Repasar la pregunta 7 del test y preguntar en el foro cuál es la versión oficial.
- [ ] Dar por buena la versión "original + 2 copias" de la regla 3-2-1 salvo que el foro diga lo contrario.
- [ ] Practicar el dibujo de la 3-2-1 aplicado a un servidor concreto (como srv1), marcando los comandos de cada flecha.
