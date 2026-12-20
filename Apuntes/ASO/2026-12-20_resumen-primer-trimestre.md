---
asignatura: Administración de Sistemas Operativos (ASO)
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-3: Linux básico, procesos y arranque, scripting en Bash), con el formato del examen y los fallos del simulacro
fuente: las 7 notas de clase de ASO del 14/09 al 23/11 (transcripciones + presentaciones UD1 y UD3 Sesión 1). El simulacro del 23/11 no tuvo documento; sale solo de la transcripción
---
# ASO · Resumen del primer trimestre

> Profesor: Jairo Bahillo Calvo · Notas de origen: [14/09](2026-09-14_clase1-presentacion.md) · [21/09](2026-09-21_primera-clase-linux-basico.md) · [28/09](2026-09-28_ud1-linux-basico.md) · [05/10](2026-10-05_repaso-procesos-hardware-arranque.md) · [19/10](2026-10-19_scripting-bash-basico.md) · [26/10](2026-10-26_parametros-argumentos-redirecciones.md) · [23/11](2026-11-23_simulacro-examen-formato-y-practica.md)

Este resumen está organizado por tarea (qué sé hacer y con qué comando), no por fecha. Cada punto indica de qué clase sale. Si dos clases se contradicen, gana la más reciente y se anota.

## 1. Formato del examen final

> [!important] Confirmado el 23/11 (clase-simulacro)
> - **Examen presencial, a boli y papel.** No hay IDE, autocompletado ni IA. En clase se usa `nano` por eso.
> - **20 preguntas de test** (2 por tema, 10 temas). **No resta por fallar.** (23/11)
> - **Parte práctica: 7 puntos**, de los cuales **entre 4,5 y 5,5 son de scripting**. El resto (1,5-2,5) sale de **SSH, cron/automatización, particiones o Samba**, y se reparte al azar entre alumnos. Esos temas son del 2.º trimestre y aún no se han visto. (23/11)
> - **Tres tipos de ejercicio de scripting:** escribir un script desde cero, **refactorizar** uno que funciona pero está mal escrito, o **encontrar errores** en uno dado. En el último, **el profesor SÍ dirá cuántos errores hay** (el año pasado no lo dijo y dio problemas). (23/11)
> - Tamaño máximo de un script en el examen: **un par de folios** a mano. (28/09)
> - Hay que **aprobar el examen con un 5** aunque la continua sea alta. La continua máxima son 10 puntos (3 actividades + 10 tests, hasta 15 posibles). (14/09)

> [!warning] Contradicción entre clases
> El 14/09 y el 21/09 el profesor habló de **4 puntos de scripting** en la práctica. El 23/11 dijo **4,5-5,5**. Prepara el rango alto. Además, el 14/09 se dijo "3 puntos de test + 7 de práctica" y el 23/11 solo se concretó "20 preguntas": la ponderación exacta del test no está reconfirmada.

Lo que el profesor dijo que **no merece más tiempo** en repaso: distribuciones, licencias y shells (solo ~2 preguntas de test por tema de media). Dedica el tiempo al scripting.

## 2. Linux básico (Tema 1)

### 2.1 Conceptos que pueden caer en el test
- **GNU/Linux:** código abierto con licencia **GPL**: el software es gratis; se puede cobrar por instalación o formación, nunca por la licencia. Es multiplataforma, multitarea, multiusuario y portable. (21/09)
- **Distribuciones** (una distro = SO + herramientas): Ubuntu (usuarios nuevos y escritorio), Debian (base de muchas otras, estabilidad), Fedora (tecnología de punta), CentOS (servidores), Alpine (muy ligera, típica en contenedores), Arch (potente pero difícil de mantener). La pregunta de Arch del simulacro era "pura de temario": el profesor admitió que no la había explicado. (21/09, 28/09, 23/11)
- **Shell por defecto:** bash en Ubuntu/Debian; zsh en Kali. (21/09)

### 2.2 Jerarquía de directorios
| Directorio | Función |
|---|---|
| `/bin` | Comandos básicos (`ls`, `mv`, `rm`) |
| `/sbin` | Comandos del administrador (root) |
| `/etc` | Ficheros de configuración |
| `/home` | Directorios personales |
| `/var` | Logs y datos variables |

### 2.3 Rutas y navegación
```bash
pwd                 # ruta actual
ls -l  /  ls -la    # (ll es un ALIAS de ls -l; puede no existir en el examen)
cd ..               # sube un nivel (con espacio, no como en Windows)
cd ~                # vuelve al home
man comando         # ayuda completa   |   comando --help  → ayuda rápida
cp [-r] origen destino
mv origen destino   # mueve o renombra
touch f1 f2         # crea ficheros vacíos (0 bytes)
rm fichero | rm *.txt | rm -rf dir   # -r recursivo, -f sin preguntar
```
- Ruta **absoluta** desde `/` o `~`; **relativa** desde donde estás.
- `ls -l` se lee: tipo (`-` fichero, `d` directorio), permisos (propietario/grupo/otros), enlaces, propietario, grupo, tamaño, fecha, nombre.
- **Aviso:** la precisión cuenta. "Hasta un `cd` te puede valer un punto": un espacio de más o una barra mal puesta cuesta puntos aunque el concepto esté bien. (21/09)
- `-f` en `rm` evita que un script se quede colgado esperando una confirmación, pero borra sin preguntar. (21/09)

### 2.4 Red (configuración y comandos)
| Familia | Fichero |
|---|---|
| Debian/Ubuntu | `/etc/network/interfaces` o `/etc/netplan/` |
| Red Hat/CentOS/Fedora | `/etc/sysconfig/network-scripts` |
| SUSE | `/etc/sysconfig/network` |
| DNS (todas) | `/etc/resolv.conf` |

```bash
ip addr add 192.168.1.100 dev eth0        # moderno
ifconfig eth0 192.168.1.100               # antiguo (requiere net-tools)
route add default gw 192.168.1.1 eth0     # antiguo
ip route                                  # tabla de rutas (la respuesta correcta en el simulacro)
ping 8.8.8.8
```
**Trampa del simulacro:** para ver la tabla de rutas la respuesta es `ip route`. `route` e `ifconfig` son antiguos y necesitan el paquete `net-tools`. (23/11)

## 3. Permisos, usuarios y grupos

### 3.1 Permisos y octal
| | Fichero | Directorio |
|---|---|---|
| `r`=4 | leer | listar |
| `w`=2 | modificar | añadir/borrar dentro |
| `x`=1 | ejecutar | entrar (`cd`) |

Se suma por bloques de 3 (propietario / grupo / otros): `rwx`=7, `rw-`=6, `r-x`=5, `r--`=4.

```bash
chmod 640 informe.txt        # rw-r-----   (ejercicio de clase, 28/09)
chmod 750 tarea.sh           # rwxr-x---
chmod u+x script.sh          # solo al propietario
chmod +x script.sh           # a todos
chown pepe fichero           # cambia propietario
chown pepe:alumnosaso fichero   # propietario y grupo a la vez
chgrp grupo fichero
```
> [!important] Qué puede pedir el examen
> **Conversión en ambos sentidos** (letras ↔ octal), por ejemplo `754` = `rwx r-x r--`. **Cuenta en bloques de 3**, no de corrido. `chown` cambia el propietario; **no da permisos** (eso es `chmod`). Nunca `777` en producción. (21/09, 23/11)

### 3.2 Usuarios y grupos
```bash
sudo groupadd alumnosaso
sudo useradd -m -d /home/pepe pepe
sudo usermod -aG alumnosaso pepe     # -aG AÑADE sin quitarle otros grupos; no cambia permisos de ficheros
id pepe                              # comprueba los grupos
sudo gpasswd -a pepe alumnosaso      # -d para quitarlo
sudo userdel -r pepe                 # borra usuario y su home
sudo groupdel alumnosaso
passwd pepe
```
Orden de trabajo: **primero el grupo, luego el usuario, luego añadirlo al grupo**. (28/09)

## 4. Procesos y memoria (Tema 2)

### 4.1 Memoria
- **Herramientas:** `free`, `vmstat`, `top`/`htop`, `/proc/meminfo`. (05/10)
- **Memoria virtual:** zona del disco que el kernel usa cuando no cabe todo en RAM. El kernel traduce direcciones virtuales a físicas con una **tabla de páginas**. (05/10)
- **Paginación vs segmentación:** el profesor dijo que **"fijo cae una pregunta"**. Hay que saber los dos nombres y que **Linux usa paginación** (bloques de tamaño fijo, normalmente **4 kB**). La segmentación (tamaño variable) ya no se usa. No hace falta calcular desplazamientos. (05/10)

### 4.2 Ciclo de vida de un proceso — "cuidado con el ciclo"
```
creación → LISTO → EJECUCIÓN → PARADO → vuelve a LISTO
                       └──────→ ZOMBI (terminado, aún ocupa su entrada en la tabla)
```
- Un proceso nuevo pasa **siempre por listo**, nunca directo a ejecución.
- **Listo → ejecución:** lo decide el planificador del kernel, con preferencia por mayor prioridad.
- **Ejecución → parado:** por una señal, una interrupción o por esperar un recurso (por ejemplo, E/S).
- **Parado → listo:** nunca pasa directo de parado a ejecución.
- **Zombi:** proceso terminado cuyo **padre no ha limpiado su entrada**. Es la respuesta del simulacro. (05/10, 23/11)

### 4.3 Comandos de procesos
```bash
ps aux              # foto fija de todos los procesos (útil con grep)
top / htop          # interactivos (htop suele no venir instalado)
kill -9 PID         # SIGKILL: termina sin limpieza
kill -15 PID        # SIGTERM: petición educada, el proceso puede capturarla
kill -1 PID         # SIGHUP: en muchos demonios, recarga la configuración
nice -n 10 comando  # lanza con prioridad
renice 5 PID        # cambia prioridad de un proceso en marcha (usa el PID)
echo $$             # PID de la bash actual (PDF 19/10; no se practicó en directo)
```
> [!important] Lo que hay que saber de memoria
> - **Diferencia entre `kill -1`, `-9` y `-15`.** Es examinable; las demás señales no hace falta.
> - **`nice`: rango -20 a 19, y cuanto MÁS BAJO, MÁS prioridad** (contraintuitivo, lo remarcó).
> - **Pregunta-trampa:** no contestes "si está atascado lo mato". Explica el procedimiento: `top`/`htop`, localizar el PID, `kill` con la señal adecuada. **Ctrl+C** resuelve media vida antes de llegar a `kill`.
> - **`fork()`** duplica el proceso: hijo idéntico al padre **salvo en el PID**. **`exec`** reemplaza el contenido del hijo por otro programa. El patrón habitual es `fork()` + `exec`. (05/10)
> - **Planificador:** Linux usa **CFS (Completely Fair Scheduler)**. FIFO atiende primero al que más lleva esperando; LIFO, al último en llegar. (05/10)

## 5. Hardware, montaje y arranque

```bash
lsblk                     # discos y particiones (sda, sdb…; hda era el disco mecánico antiguo)
lspci / lsusb             # dispositivos PCI/USB ("se usan una vez en la vida")
lsmod / modprobe          # módulos del kernel
sudo systemctl start sshd   # arrancar ahora
sudo systemctl enable sshd  # arrancar en el próximo inicio (NO arranca ahora)
```
- **Montaje:** en Linux toda unidad nueva necesita un **punto de montaje** explícito (`/mnt/usb` o `/media/usb`). Sistemas de archivos mencionados: ext4 y ZFS. El detalle de volúmenes llega en el Tema 7. (05/10)
- **BIOS vs UEFI:** BIOS es legacy (modo texto); UEFI es moderna, con entorno gráfico y Secure Boot. (05/10)
- **Orden de arranque:** **BIOS → GRUB (bootloader) → kernel → `systemd`**. GRUB nunca va antes de la BIOS. (23/11)

> [!important] Trampa del simulacro: `enable` ≠ `start`
> `enable` activa el arranque automático en el siguiente inicio, pero **no arranca el servicio ahora**. Para tenerlo activo ya y que persista hacen falta **los dos**. (23/11)

## 6. Scripting en Bash (Tema 3) — lo que más puntúa

### 6.1 Esqueleto de un script
```bash
nano script.sh
#!/bin/bash          # primera línea, SIEMPRE; hay que escribirla a mano en el examen
# comentario
echo "Hola mundo"
chmod +x script.sh   # sin esto: "Permission denied"
./script.sh
```
- Un script es **texto plano con comandos secuenciales**. Se escribe con `nano`/`vi`/un IDE, **nunca en Word**.
- **Plantilla para no repetir:** crea `esqueleto.sh` con shebang y `chmod +x`, y cópiala con `cp esqueleto.sh nuevo.sh` (los permisos se heredan). (19/10)

### 6.2 `echo`
| Forma | Efecto |
|---|---|
| `echo "texto"` | Imprime y salta de línea |
| `echo -n "texto"` | Sin salto de línea |
| `echo -e "a\tb\nc"` | Interpreta `\t` (tabulador) y `\n` (salto). **Sin `-e` salen literales** |

Pon siempre **comillas dobles** alrededor del texto.

### 6.3 Variables
```bash
nombre=Jairo           # SIN espacios alrededor del =, SIN $ al declarar
echo "$nombre"         # el $ solo al LEER
echo '$nombre'         # comillas simples: imprime el literal $nombre
```
- Bash **no tiene tipos**. El nombre no lleva tildes, eñes ni espacios, **no empieza por número** y distingue mayúsculas (`Carpeta` ≠ `carpeta`). No uses palabras reservadas (`cd`). Una variable mal escrita **no rompe el script**: sale vacía. (19/10, 28/09)
- **Variables del sistema que hay que saber** (examinables): **`$USER`**, **`$HOME`**, **`$PWD`**. La presentación añade `$PATH`; sin confirmar si es examinable. (19/10)
- **Fecha:** `$(date +%d-%m-%Y)`. **No hay que memorizar el formato:** en el examen el profesor da la sintaxis de `date`; lo que se evalúa es **dónde colocarla**. Si el formato lleva un espacio, entrecomíllalo o te da "operando extra". (28/09)
- **Cuatro formas de dar valor a una variable:** un literal, una operación, `read`, o una variable del sistema. (26/10)

### 6.4 Entrada de datos: teclado vs argumentos
```bash
read -p "Introduce tu nombre: " nombre   # por teclado (el script se detiene)
./saludo.sh Ana 19                        # por argumentos: $1=Ana, $2=19
```
| Variable | Contiene |
|---|---|
| `$0` | Nombre del script (no es "el primer argumento") |
| `$1`, `$2`… | Argumento por posición (si no se pasó, está vacía; no da error) |
| `$#` | Cuántos argumentos se pasaron |
| `$@` | Todos los argumentos |

> [!important] Cómo lo preguntará
> El examen **no dirá qué comando usar**: dirá "pídelo **por teclado**" (`read`) o "pásalo **por argumentos**" (`$1`…). Hay que saber a cuál corresponde cada uno. **Declarar una variable, pedir un dato y mostrarlo es "básico, básico, básico" y se pide de memoria.** (26/10)

- **Los argumentos se separan por espacios.** `./s.sh María Eugenia 25` da 3 argumentos; `./s.sh "María Eugenia" 25` da **2**. Las comillas agrupan. Esto salió en el simulacro (la pregunta de `"Hola" "qué tal"` = 2 parámetros). (26/10, 23/11)
- **Hábito recomendado:** guarda el argumento en una variable al principio (`num1=$1`). (26/10)
- **Argumentos vs `read`:** los argumentos automatizan bien (el script corre solo); `read` obliga a que alguien pulse teclas. Los comandos reales (`cp`, `chmod`) funcionan por argumentos. (26/10)

### 6.5 Aritmética (solo enteros)
```bash
suma=$((a + b))     # dentro de $(( )) las variables van SIN $
echo $((17 % 5))    # → 2  (módulo = resto)
echo $((7 / 2))     # → 3  (división entera; 7.5 da error)
```
Operadores: `+ - * / % **`. Precedencia como en matemáticas.

> [!important] Trampa de paréntesis (simulacro 23/11)
> Una media mal escrita `$((n1 + n2 + n3 / 3))` divide solo `n3`. Hay que **envolver toda la suma en un segundo paréntesis**: `$(((n1 + n2 + n3) / 3))`.

Ejercicios tipo que el profesor avisó para el examen: **calculadora, área/perímetro de un rectángulo, Celsius→Fahrenheit (`grados*9/5+32`), minutos→horas (`/60` y `%60`)**. Las **fórmulas las dará él**; lo evaluable es **construir el programa**. (26/10)

### 6.6 Redirecciones
```bash
echo hola > pepe.txt      # > machaca el fichero
echo adiós >> pepe.txt    # >> añade al final
```
Para un registro: **la primera vez `>`, después `>>`**. Si todas llevan `>`, solo queda la última línea. Los registros con fecha son un uso típico de administración. (26/10)

### 6.7 Condicional `if` (lo único de control visto hasta ahora)
```bash
if [ $# -ne 2 ]; then
    echo "Necesito 2 parámetros y uso: $0 total usada"
    exit
fi
if [ $porcentaje -ge 90 ]; then ... else ... fi
```
Comparadores vistos: `-ne` (distinto), `-ge` (mayor o igual), `-lt` (menor que). Para saber si una ruta existe **y es un directorio** se usa **`test -d`**/`[ -d ruta ]`; `-f` es para ficheros y `-x` para permiso de ejecución. Aún **faltan `for`, `while` y `switch`** (2.º trimestre). (23/11)

## 7. Los tres tipos de ejercicio de scripting

Método que repitió el profesor: **desgrana el enunciado en tareítas** (validar parámetros → guardar en variables → calcular → mostrar → decidir) en vez de escribirlo todo de golpe.

### 7.1 Escribir desde cero — `memoria.sh` (dificultad media-baja)
Recibe 2 parámetros (total y usada, en MB). Si no son 2, muestra el modo de uso. Si lo son, calcula libre y porcentaje usado; si el porcentaje es ≥ 90, avisa de que se usará swap.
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
if [ $porcentaje -ge 90 ]; then
    echo "Memoria casi llena, el sistema empezará a usar swap"
else
    echo "Memoria correcta"
fi
```

### 7.2 Refactorizar — notas/media
Reglas de "buen código" que pidió: **comprobar los parámetros al principio**, **variables con nombre** para los argumentos, **calcular la media una sola vez**, **`else` en vez de condiciones contrarias repetidas**, indentar con 4 espacios y un mensaje de error con el modo de uso.
```bash
nota1=$1; nota2=$2; nota3=$3
media=$(((nota1 + nota2 + nota3) / 3))
if [ $media -ge 5 ]; then echo "Aprobado"; else echo "Suspenso"; fi
```

### 7.3 Encontrar errores — el que más peso tiene
El del simulacro era una **copia de seguridad con 4 errores**, el más "de administrador" (rutas, variables, copia recursiva, permisos `754`, log con fecha). Los errores confirmados:
1. Falta **`-p` en `mkdir`** (no crea subcarpetas que no existen).
2. Falta **un espacio** entre dos elementos de una línea.
3. Nombre/referencia de la **variable** del directorio de respaldo mal puesto.
4. El **`chmod 754`** mal escrito o mal aplicado (el detalle exacto no quedó claro en la grabación).

Los errores típicos que el profesor usa de forma recurrente (19/10, ejercicio de los 3 fallos):
| Error | Síntoma |
|---|---|
| Espacios alrededor del `=` (`nombre = Luis`) | `command not found` |
| Falta el `$` al leer (`echo "Hola, nombre"`) | Imprime la palabra `nombre` |
| Comillas simples en vez de dobles | Imprime el literal `$nombre` |
| Shebang mal escrito | "orden no encontrada" |
| Nombre de variable distinto en `read` y en `mkdir` (mayúsculas incluidas) | El comando recibe una variable vacía |
| `$nombre=Jairo` (`$` al declarar) | **"0 en la pregunta"** según el profesor |

## 8. Resumen de trampas y avisos de examen

| Tema | Trampa |
|---|---|
| Permisos | Contar en bloques de 3; `chown` no da permisos |
| Rutas | `ip route`, no `route`/`ifconfig` |
| Procesos | Zombi = terminado sin que el padre limpie; ciclo sin pasar de parado a ejecución; `nice` más bajo = más prioridad |
| Arranque | BIOS → GRUB → kernel → systemd; `enable` ≠ `start` |
| Variables | `$` solo al leer; comillas simples no sustituyen |
| Argumentos | Comillas agrupan; `$#` cuenta los reales aunque no los uses |
| Aritmética | Solo enteros; paréntesis extra en medias; dentro de `$(( ))` sin `$` |
| Test "¿qué hace esta línea?" | Vale solo la respuesta **literal y exacta** (el resultado numérico), no la genérica |
| Cualquier pregunta | **Nunca en blanco**; el test no resta |

## 9. Pendiente y sin confirmar
- **2.º trimestre:** `for`, `while`, `switch`, arrays, SSH, cron/systemd, particiones, Samba y LDAP. Los 3 últimos temas se dan "a tiro fijo" con las 4-5 cosas esenciales de cada uno. (14/09)
- La **presentación del 26/10** no se recibió: la tabla de "tipos de parámetros" está inferida y no se sabe si hay un cuarto (`$*`).
- La **ponderación exacta** del test en la nota del examen no está reconfirmada.
- **`$PATH`** aparece en la presentación; si es examinable, no se confirmó.
- El detalle del **`chmod 754` erróneo** del ejercicio de los 4 errores no quedó claro; conviene mirarlo si el profesor cuelga el material.
- Los **números de la demo de `memoria.sh`** salieron deformados en la transcripción: la lógica es fiable, la aritmética mostrada no.
- Sigue sin confirmar si hay que entregar un **borrador del proyecto** de ASO.
