---
asignatura: Ciberseguridad
fecha: 2026-11-24
tema: "Corrección en clase del simulacro de los Temas 1-4: enunciado, solucionario oficial y matices que el profesor añadió en directo"
fuente: transcripción de la clase (43 min) + enunciado oficial `CIBER_Simulacro_T1-4.pdf` (4 págs.) + `CIBER_Simulacro_T1-4_Solucionario.pdf` (2 págs.), ambos del profesor. El simulacro en sí se hizo en casa unos días antes (no hay transcripción de eso); esta nota es la clase de corrección.
---
# Ciber · 24/11 · Corrección del simulacro (Temas 1-4)

> Anterior: [Repaso para el simulacro (17/11)](2026-11-17_repaso-simulacro-formato-examen-y-que-estudiar.md) · Profesor: Damián Sualdea Soy

El profesor proyecta el enunciado y el solucionario y va corrigiendo en voz alta, comentando por qué pone cada respuesta y, en dos casos, **corrigiendo el propio simulacro** porque una pregunta se le había "colado" sin haberse trabajado en clase.

> [!important] Lo imprescindible
> - **No puntúa**, es un ensayo del examen de mayo. 60 min, sin ordenador, tres bloques sobre 10: **test 15×0,2=3**, **cortas 3×1=3**, **interpretación 4×1=4** (cada interpretación con dos apartados de 0,5).
> - **El test no penaliza nunca**: "contesta siempre".
> - ⚠️ **Corrección en vivo: la pregunta de dimensionar el SAI (test, nº 7) NO entra.** El profesor dice explícitamente que se le coló por error, que no se hizo esa práctica en clase y que **"esta desaparecerá"** de futuros simulacros/exámenes. **Esto corrige lo que decían los PDFs de repaso del 17/11** ("dimensionar el SAI sí entra"): la fuente que manda aquí es la palabra directa del profesor sobre su propio simulacro, no el PDF de repaso. He actualizado la nota del 17/11 con este aviso.
> - **El pilar que "añade el temario" a la tríada es *fiabilidad*** (pregunta 1), pero el propio profesor admite que es arbitrario: "no sé qué es el cuarto… lo he sacado del temario". No lo discutas en el examen, contesta lo que pide el enunciado (fiabilidad), aunque filosóficamente podría ser cualquiera de las cuatro opciones.
> - **Aviso nuevo para el 2.º trimestre:** en Ciber o en SAD (no precisó cuál) **habrá que saber dibujar la criptografía asimétrica** (probablemente firma o autenticación). Apúntalo como pendiente.
> - El examen de mayo cubre **10 temas** (aquí solo 4); mismo formato, con más preguntas repartidas.

## Test · corrección y matices (15 preguntas, 0,2 cada una)

| # | Respuesta oficial | Qué añadió el profesor en clase |
|---|---|---|
| 1 | b) fiabilidad | Lo saca directamente del temario; admite que "cualquiera de las otras" le hubiera valido como razonamiento, pero la correcta por enunciado es esta |
| 2 | b) día cero | — |
| 3 | a) el nombre / la nota 0-10 | El CVE es el código público; el CVSS, el rango de peligrosidad (no solo intensidad: también si hay parche, el momento, etc.) |
| 4 | b) el NVD del NIST | Aviso: cuidado con Exploit-DB como fuente, "está llena de vulnerabilidades para *script kiddies*" |
| 5 | b) la disponibilidad | — |
| 6 | b) corriente hasta que arranca el generador | — |
| 7 | b) ÷ 0,6 para pasar a VA | ⚠️ **El profesor dice en directo que esta pregunta se coló por error** ("no hicimos práctica, con lo cual ni la miramos… esta desaparecerá") y que no debe darse por examinada. Ver aviso arriba |
| 8 | c) MD5 | Roto por colisiones. Al enumerar los demás rotos se confunde un segundo y dice "AES" antes de corregirse a sí mismo: los rotos de cifrado simétrico son **DES y RC4**, AES está bien |
| 9 | b) simétrico una clave / asimétrico dos | Avisa del dibujo de criptografía asimétrica pendiente (ver arriba) |
| 10 | b) no poder deshacerse | — |
| 11 | b) `/etc/shadow` | Aclara `/etc/passwd` (usuarios), `/etc/hosts` (DNS local) y `~/.bashrc` (alias de arranque de la shell) como distractores |
| 12 | b) prueba candidatas, las hashea y compara | — |
| 13 | b) 3 copias, 2 soportes, 1 fuera | Confirma: "3 copias" = **la original + 2 copias**, en 2 soportes distintos, 1 fuera del edificio (puede ser la nube, o un producto como S3) |
| 14 | c) backup restaurado para probarlo | Un RAID no es copia aunque sea en espejo: "es un trabajo de discos en espejo", no una copia de seguridad |
| 15 | b) copia bit a bit + hash | Antes de responder pregunta qué falta además del hash: la respuesta que busca es **bloquear el disco en escritura** (no está entre las opciones, pero lo señala como lo que se le olvidó incluir como opción de examen) |

## Cortas · modelos de respuesta (1 punto cada una)

> [!note] Cómo corrige el profesor las cortas
> Busca palabras concretas, no la redacción. "3 o 4 líneas de verdad": nada de párrafos largos ni frases sueltas. En vulnerabilidad/amenaza/riesgo busca literalmente la palabra **"probabilidad"** para el riesgo.

**A. Vulnerabilidad, amenaza y riesgo, con ejemplo.**
- **Vulnerabilidad:** lo que le afecta al activo (el fallo). **Amenaza:** el sujeto o la vía que aprovecha la vulnerabilidad (atacante, malware, incendio). **Riesgo:** **probabilidad** de impacto cuando la amenaza se materializa.
- Ejemplos que el profesor valida: el puerto 22 abierto a todo el mundo (vulnerabilidad), bots haciendo fuerza bruta (amenaza), riesgo alto si además la contraseña es débil. También vale referenciar el propio laboratorio del VSFTPD o un servidor genérico ("SATU1").

**B. Regla 3-2-1 y qué NO es copia.**
- **3 copias** (la original + 2), en **2 soportes distintos**, **1 fuera del sitio** (ejemplo que dio: un bucket S3 de AWS, "cuesta casi nada", lo presentará próximamente como laboratorio de SAD).
- NO son copia (cualquier par vale): **RAID** (es redundancia de discos, no copia), **sincronizar con la nube** (replica también el borrado/cifrado del ataque) y **una copia que nunca se ha restaurado/probado** (el profesor destaca esta última como la que más le gusta, "muy real").

**C. Hash antes/después y cadena de custodia.**
- El hash se calcula para comprobar **integridad**: si se modifica un solo bit, el hash cambia por completo, así que si antes y después coinciden, nada se ha alterado en ningún paso.
- La **cadena de custodia** certifica que nadie ha alterado la prueba desde que se accedió al disco hasta que se analiza (y, si llega a juicio, que es admisible).

## Interpretación · corrección y matices (4 ejercicios, 0,5 por apartado)

**D. Salida de `nmap -sV`.**
- La columna VERSION da el servicio y su versión exacta; le sirve al auditor para **buscar esa versión en el NVD** y ver si tiene un CVE conocido.
- El servicio con el fallo famoso es **`vsftpd 2.3.4`** (la puerta trasera del `CVE-2011-2523`). Qué hacer al encontrarlo: **actualizar** y, mientras tanto, **restringir el acceso** al puerto. El profesor aclara que saber *qué* versión tiene un CVE conocido no hace falta memorizarlo: **se consulta en el NVD**, no se da por sabido de memoria.

**E. `unshadow` + John the Ripper.**
- `unshadow` combina `/etc/passwd` (usuario) y `/etc/shadow` (hash) en un único fichero que John puede leer: "básicamente adjuntarlos en un único archivo".
- Ana y Luis caen porque sus contraseñas están en el diccionario (`rockyou`); Eva no cae porque **no está en el diccionario**, no (solo) por ser "robusta" en abstracto — el profesor insiste en que la respuesta exacta que busca es esa. Lo que hace fuerte una contraseña: la **longitud**, no la complejidad de los caracteres (cita a Snowden: mejor una frase larga que una palabra corta con símbolos).

**F. Adquisición con `dd` + `sha256sum`.**
- `dd` copia bit a bit. `conv=noerror,sync`: si hay un error de lectura, **que siga** copiando igualmente (rellenando) en vez de detenerse — "yo la pongo siempre para que, si hay errores, siga".
- El hash antes y después confirma la **integridad**: que la copia es idéntica y que no se ha modificado nada en el proceso.

**G. Ficha CVE/CVSS (`CVE-2011-2523`, CVSS 9.8).**
- 9.8 = crítico: grave y fácil de explotar. El profesor lee el vector (`AV:N/AC:L/PR:N/UI:N`: explotable por red, baja complejidad, sin credenciales, sin interacción) pero aclara **que no hay que saberlo de memoria** ni memorizar las siglas del vector: solo hay que saber leer la nota final y la etiqueta (crítica).
- Herramienta para comprobar si es explotable: **Metasploit** (para explotar) u **OpenVAS/Nessus** (escáner de vulnerabilidades conocidas, sin explotar). Para protegerse: **contener/mitigar primero** (cerrar el puerto, restringir acceso) y **actualizar/parchear** después.

## Dudas y cosas sin confirmar

- **Pregunta del pilar "fiabilidad":** el propio profesor duda de que sea la mejor opción conceptualmente, pero confirma que es la que pide el enunciado según el temario.
- **Dibujo de criptografía asimétrica:** anunciado para el 2.º trimestre, sin precisar si será en Ciber o en SAD, ni la fecha.
- **Peso exacto de cada pregunta en el examen real de mayo:** sin confirmar (el profesor dice "jugaría que hasta 5 puntos" refiriéndose a otro reparto, sin cerrarlo).

## Logística y para llevar a casa

- [ ] Corregir tu propio simulacro contra el solucionario oficial y esta nota, prestando atención a los dos puntos que el profesor matizó en directo (pregunta 1 y, sobre todo, **ignorar la pregunta 7 del SAI**).
- [ ] Apunta el dibujo de criptografía asimétrica pendiente para el 2.º trimestre.
- [ ] Próximo contenido anunciado: laboratorio con **Amazon S3** para copias de seguridad (lo presentará "el próximo día"); también empieza la parte de laboratorios y hacking ético "más en serio" en el 2.º/3.º trimestre.
