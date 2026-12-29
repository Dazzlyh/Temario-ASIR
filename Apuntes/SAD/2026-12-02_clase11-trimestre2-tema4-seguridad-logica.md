---
asignatura: Seguridad y Alta Disponibilidad (SAD)
fecha: 2026-12-02
tema: "Clase 11 · Inicio del 2.º trimestre: calendario y evaluación, Actividad 2, y Tema 4 (seguridad lógica): mínimo privilegio, autenticación/MFA, AAA, usuarios, grupos y permisos en Linux, y logs de acceso"
fuente: transcripción de la clase (~85 min, profesor Damián Sualdea Soy) + diapositivas `SAD_Clase11_diapositivas.pdf` (14 págs., presentación del trimestre) + apuntes propios de Dani (los puntos que él marcó como relevantes van resaltados). La fecha es la del nombre del fichero de la grabación (02/12, miércoles); Dani escribió 01/12, que es martes.
---
# SAD · 02/12 · Clase 11: Trimestre 2 y Tema 4 (seguridad lógica)

> Anterior: [Corrección del simulacro (25/11)](2026-11-25_simulacro-correccion-en-clase.md) · Profesor: Damián Sualdea Soy · Las diapositivas solo cubren la presentación del trimestre y las 3 ideas iniciales del Tema 4; el resto (comandos, permisos, logs) es de la clase en directo.

> [!important] Lo imprescindible
> - **Entrega de la Actividad 2 (copias): 18 de enero.** Se monta sobre `srv1` (o el servidor que quieras), y el laboratorio de diciembre arranca el montaje. No la dejes para el final.
> - **Temario del trimestre:** Tema 4 seguridad lógica y control de acceso (diciembre), **Tema 5 criptografía** (enero, el **tema estrella**), Temas 6 y 7 antimalware y redes (febrero). **Simulacro: 24 de febrero.**
> - **Examen: la criptografía cae "tal cual"**: explicar cifrado simétrico y asimétrico (cifrado y firma), interpretar instrucciones de `openssl` y dibujar cómo funciona HTTPS. Detalle en la sección 7.
> - **Del Tema 4, lo que él suele preguntar en test:** los permisos numéricos (`755`, `750`, `777`, `644`...), la diferencia entre `chown` y `chmod`, y las 3 A (autenticación, autorización, trazabilidad).

## 1. Calendario y evaluación
| Cuándo | Qué |
|---|---|
| **Diciembre** | Tema 4 · seguridad lógica y control de acceso (usuarios, permisos, arranque) |
| **Enero** | Tema 5 · criptografía · **entrega Actividad 2: 18/01** |
| **Febrero** | Temas 6 y 7 · antimalware y redes · se explica la Actividad 3 · **simulacro 24/02** |
- **Sin clase en Navidad; se vuelve el 13/01.** El puente de diciembre ocupa el 6, 7 y 8; **el miércoles 9 es lectivo**.
- **Cómo se aprueba (igual que el 1.er trimestre):** el **examen presencial de mayo** decide: **≥ 5 sobre 10**, si no el módulo no está superado. Las actividades y los test **suman por encima** de ese 5 (no hacen media): **Actividad 1 (3) + Actividad 2 (3) + Actividad 3 (4) + test (5) = 15 puntos**, acumulables hasta un máximo de 10.
- Sobre la **Actividad 3**: la diapositiva dice que se explica en febrero; en la clase dijo que "empieza a asomar" y que está "muy cercana". **Sin confirmar cuándo se entrega.**
- Dijo (dudando) que el 18/01 coincide con otra entrega ligada al TFC. **Sin confirmar; no quedó claro.**

## 2. Actividad 2 · copias de seguridad
- **Qué es:** la política de copias del servidor: **completa semanal + incremental diaria con `cron`**, la **restauración** y la **regla 3-2-1**. "Ya sabes hacerla: es lo del Tema 3". Individual.
- Se puede montar sobre cualquier máquina Linux; margen de sobra.
- **Discrepancia a aclarar:** en el enunciado que enseñó en pantalla aparece **un apartado nuevo de control de acceso lógico** (gestión de usuarios y contraseñas), mientras la diapositiva dice que la Actividad 2 son solo las copias. Dijo que **las 2 primeras partes ya se pueden hacer** y que **la última** (arranque/BIOS) quedaba para la vuelta de enero. **Sin confirmar** qué partes componen el enunciado final; compáralo con el PDF del aula.

## 3. Del Tema 3 al Tema 4: seguridad física frente a lógica
| Seguridad física (Tema 2) | Seguridad lógica (Tema 4) |
|---|---|
| Protege el **soporte**: sala, equipos, corriente | Protege el **acceso**: el software, los datos y quién puede tocarlos |
- **Qué protege:** el software, los datos y las **cuentas de usuario**. **Frente a qué:** accesos no autorizados, **contraseñas débiles**, un usuario que hace más de lo que debe, o uno legítimo que se equivoca. **Con qué:** usuarios y grupos, permisos, contraseñas y claves, y el **registro de quién hace qué**.
- El enemigo ya no es el fuego ni el corte de luz, es el **acceso indebido**.

## 4. Mínimo privilegio · la regla de oro
- **Cada usuario y cada programa tiene solo los permisos que necesita, y ninguno más.** Si una cuenta con pocos permisos se compromete, **el daño es pequeño**; si era la del administrador, se lo llevan todo (el profesor lo llamó el **alcance** o *scope* del daño).
- **Linux lo hace de forma nativa:** entras como usuario normal y solo eres administrador con `sudo`. **Windows**, históricamente, no (el usuario es administrador sin más).
- **Cuentas de servicio:** cada servicio tiene su propio usuario del sistema (los ves en `/etc/passwd`) con shell **sin acceso interactivo** (`/usr/sbin/nologin` o `/bin/false`). Un Ubuntu trae **decenas de usuarios** de este tipo (el profesor contó unos 38; ojo: lo dijo de memoria). Cuéntalos con `wc -l /etc/passwd`.
- **Bases de datos:** al crear la BD de WordPress o Moodle se crea **un usuario con acceso solo a esa BD** (`GRANT` limitado), **nunca `root` para todo**. Si pierdes ese usuario, rompen el WordPress pero **no pueden saltar a otra base de datos**.
- **No todos son `root`:** el administrador es una excepción; el resto, solo lo suyo. Los que necesiten `sudo` van al grupo `sudo` (o a `/etc/sudoers`).
- **`root` no se "bloquea" en la práctica:** un compañero afirmó que no se puede bloquear; el profesor dijo que no es inbloqueable pero está protegido. **Sin confirmar.** Dato general (no dicho en clase): en Ubuntu la cuenta `root` viene sin contraseña definida, y se entra con `sudo`.

## 5. Autenticación, MFA y política de contraseñas
- **Contraseñas:** mejor **largas** que complejas ("grandes"); mayúsculas, minúsculas, números y símbolos suman; **se guardan cifradas** (hash) en una base de datos de usuarios.
- **Política de contraseñas (en Linux o con GPO en Windows):** longitud mínima, **complejidad**, **caducidad** (ejemplo dicho: 90 días, con `chage -M 90 <usuario>`: la orden se entiende en la transcripción, **inferencia mía**), **historial** (que no repitan contraseñas antiguas) y **bloqueo tras varios intentos fallidos**.
- **Trampa conocida:** si solo hay un **historial de N contraseñas**, un usuario puede encadenar N cambios y volver a la de siempre. La política sola no basta: hace falta **cultura de ciberseguridad**.
- **MFA / doble factor:** algo que sabes + algo que tienes/eres: **llave USB de seguridad** (tipo FIDO), **token con semilla** (genera un número que debe coincidir con la semilla del servidor), app de autenticación o **biometría**. (El profesor mencionó una llave de Google "Titán", sin tenerlo claro: **sin confirmar** el nombre.)
- **SSH por clave:** al bajar la clave privada de AWS, la **pública ya está en el servidor**. Con la clave privada demuestras quién eres y **desaparece la contraseña**: solo usuario y clave.

## 6. Las 3 A: autenticación, autorización, trazabilidad
| | Pregunta | Cómo |
|---|---|---|
| **Autenticación** | ¿Quién eres? | Usuario + contraseña, clave SSH, MFA |
| **Autorización** | ¿Qué puedes hacer? | Permisos, **grupos**, **roles** (en AWS: IAM) |
| **Trazabilidad** | ¿Qué hiciste? | Registros (**logs**): quién tocó qué y cuándo |
- **Roles / grupos:** en lugar de dar permisos usuario a usuario, se asignan a **grupos o roles** predefinidos y se mete al usuario en el grupo. En **Windows Server** (Active Directory) son los **grupos de seguridad** (con GPO); el profesor dijo "perfiles" y un compañero lo corrigió: en Windows se llaman **grupos de seguridad**.
- **La trazabilidad es la más difícil de medir:** hay que montar un sistema que recoja los logs de firewall, aplicaciones y accesos. Habló de meter un **SIEM con agentes** (la transcripción dice "wisuf"; **es probable que sea Wazuh**, sin confirmar) en el servidor del laboratorio.

## 7. Cifrado y criptografía (avance del Tema 5)
- **El examen incluye criptografía a nivel de "explicación completa"**: cómo funciona el cifrado **simétrico** y el **asimétrico** (cifrado y firma), instrucciones de **`openssl`** para interpretar y el **funcionamiento de HTTPS con dibujos**. Será un "tema cerrado", y **antes de verlo hay que ver el documental de Enigma** (dijo que habrá unas **15 preguntas de test** sobre él, "creo").
- **Herramientas del tema:** **Kleopatra** (llaveros = claves públicas compartidas, correo y documentos cifrados, firma), **X.509**, **PKI**, **CA raíz e intermedias**, certificados **autofirmados** (el navegador no se fía: "si te firmas a ti mismo, no eres nadie") y **la base legal** (directivas europeas sobre firma electrónica; el DNI electrónico como ejemplo).
- **Sin verificar:** dijo que el DNIe pasó de huella **SHA-1 a 512 bits**; y mencionó el rumor de que un investigador habría roto un algoritmo con ayuda de Claude: lo calificó de **bulo no oficial**.

## 8. Laboratorio: usuarios, grupos y permisos en Linux (demo del profesor)
> Contraseñas: son del laboratorio y las puso en directo; aquí no se escriben. Usa tú las tuyas.

### 8.1 Crear usuarios y grupos
| Orden | Qué hace |
|---|---|
| `sudo adduser laura` | **Interactivo**: crea el usuario, su **grupo propio**, su `/home/laura`, un **UID desde 1000** y pide contraseña y datos (nombre, etc.). "Te lo hace todo" (clase) |
| `sudo useradd laura` | Más **básico** y apto para **scripts** (por defecto no crea el home sin `-m`; dato mío) |
| `sudo groupadd contabilidad` | Crea el grupo |
| `sudo usermod -aG contabilidad laura` | **Añade** a `laura` al grupo (con `-a`, **sin** quitarle los otros) (clase: se oye `-G`; la `-a` es precisión mía) |
| `id laura` | Muestra **UID, GID y grupos** |
| `grep laura /etc/passwd` | Datos de la cuenta: UID, GID, home, shell |
| `sudo passwd laura` | Cambia su contraseña (la hace root, sin saber la actual) |
- **UID y GID de `root`: 0.** Usuarios normales: desde 1000.
- **Cambiar de usuario:** `su laura` (pide la contraseña de `laura`) / `sudo su laura` (**no pide contraseña**: te autentica `sudo`, no `laura`, explicación de un compañero). `exit` para volver.
- **`laura` no es administradora:** `sudo` le falla. **`ubuntu` sí** (está en el grupo `sudo`).

### 8.2 Permisos `rwx`
- `ls -l` muestra: **tipo + 3 bloques `rwx`** = **propietario / grupo / otros** (el profesor llamó al último "el universo", *others*).
- **Valores:** **r = 4, w = 2, x = 1**. Se suman: `7 = rwx`, `6 = rw-`, `5 = r-x`, `4 = r--`, `0 = ---`.
  - **`755`** carpetas habituales · **`644`** ficheros habituales · **`750`** dueño total, grupo lee y entra, otros nada (como el `/home/laura` por defecto en Ubuntu) · **`777`** peligroso: **todo el mundo puede leer, escribir y ejecutar**.
- **En un directorio:** **`r` = listar**, **`w` = crear/borrar dentro**, **`x` = entrar y atravesar** (`cd`). **Sin `x` en el directorio no llegas a sus ficheros**, aunque el fichero sea legible (lo comprobó un compañero y el profesor lo reconoció: "esto no lo sabía").
- **`chmod`** cambia **permisos**: `chmod 750 fichero`, `chmod +x script.sh`, `chmod -R` (recursivo). **`chown`** cambia **propietario y/o grupo**: `sudo chown laura:contabilidad fichero`. (El profesor: "`chown` da la llave a una persona, `chmod 777` deja la puerta abierta".)
- **Un grupo con `rw`** (`660`/`664`) deja que **todos los de ese grupo** trabajen el fichero: por eso se mete a usuarios en `contabilidad` y a ese grupo se le da el control.
- **`umask`** es la máscara por defecto de los permisos de lo nuevo, **no** los permisos de un fichero ya creado (un compañero los confundió en clase).
- **Demostración:** `ubuntu` no entra en `/home/laura` (`Permission denied`, por tener `750`); tras `chmod +x` sobre `/home/laura` (dar `x` a todos) entra a la carpeta pero **sigue sin poder leer** su contenido.

## 9. Auditoría: logs de acceso
| Orden | Qué enseña |
|---|---|
| `sudo grep <usuario> /var/log/auth.log` | **Autenticaciones y sudo**: quién ha entrado y quién lo ha intentado (necesita `sudo`: `laura` no tiene acceso a `/var/log`) |
| `last` | **Últimos inicios de sesión** (lee `/var/log/wtmp`); si no entraste por SSH puede salir poco |
| `lastb` | Intentos **fallidos** (necesita `sudo`; **dato mío**, no dicho en clase) |
| `tail`/`less` sobre `auth.log` | El fichero lo recoge todo, **lo último al final** |
- **`/var/log/auth.log` es "superimportante"**: ahí están todos los accesos y los intentos de intrusión. El profesor lo conecta con el análisis forense de Ciber.

## 10. Arranque: BIOS y GRUB (anuncio)
- Próxima parte del tema: **proteger el acceso desde el arranque**. **BIOS/UEFI** (la ROM de la placa base): contraseña, **bloqueo de arranque por USB**; **GRUB** (el gestor de arranque de Ubuntu): protegerlo con contraseña.
- El profesor llamó a la BIOS "pequeño sistema operativo"; técnicamente es **firmware**. **Precisión mía.**
- **Laboratorio pendiente:** en una VM no hay BIOS física que tocar, así que un compañero propuso **emuladores de BIOS en web** (Lenovo) y otro ofreció preparar una web con una BIOS manejable. El profesor lo estudiará y preparará una práctica. **No entra en el temario hasta que la prepare.**

## 11. Lo que viene
1. **Próxima clase:** el control de acceso en `srv1`, manos en la terminal: usuarios y grupos, permisos `rwx`, `sudo` y logs; también políticas de contraseñas.
2. **Después:** acceso en el arranque (BIOS y GRUB) y en el sistema operativo; explicación de la Actividad 2.
3. **Laboratorio de diciembre:** montas el control de acceso sobre `srv1` y **arrancas la Actividad 2** antes del parón. Habrá una práctica de permisos paso a paso.
4. **AWS en Navidad:** el profesor dará de alta más cursos de AWS Academy. Si te quedas con poco crédito, **avísale**; habrá reunión previa en Navidad.

## Pendiente y sin confirmar
- **Fecha de la clase:** 02/12 por el nombre del fichero (miércoles); Dani escribió 01/12 (martes). Si la sesión fue el 01/12, hay que renombrar el fichero.
- Partes exactas de la **Actividad 2** (¿incluye control de acceso lógico?) y **fecha de entrega de la Actividad 3**.
- Si **`root`** se puede bloquear.
- **Valores concretos** de la política de contraseñas (longitud mínima, caducidad): el profesor dijo "12" y "90 días" entre ruido de audio; **sin confirmar**.
- Qué **SIEM** usarán en el laboratorio (probable Wazuh).
- **Materiales no recibidos:** el enunciado de la Actividad 2 y la práctica de BIOS.
