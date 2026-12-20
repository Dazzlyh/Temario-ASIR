---
asignatura: Ciberseguridad
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-4: qué se protege, seguridad física, criptografía/contraseñas/copias, análisis forense), con formato de examen y fallos del simulacro
fuente: las notas de clase de Ciber del 15/09 al 24/11 (transcripciones, diapositivas y PDFs del profesor recibidos el 25/11, enunciado y solucionario oficiales del simulacro). No incluye el Lab 5 del 10/12, que ya es del 2.º trimestre
---
# Ciber · Resumen del primer trimestre

> Profesor: Damián Sualdea Soy · Notas de origen: [pilares 22/09](2026-09-22_clase2-pilares.md) · [Lab 1 24/09](2026-09-24_lab1-paseo-por-kali.md) · [vulnerabilidades 29/09](2026-09-29_clase3-donde-falla-un-sistema.md) · [física y SAI 06/10](2026-10-06_clase4-seguridad-fisica-sai.md) · [cripto 13/10](2026-10-13_clase5-criptografia.md) · [contraseñas y copias 20/10](2026-10-20_clase6-contrasenas-copias.md) · [Lab 3 22/10](2026-10-22_lab3-contrasenas-generar-identificar-romper.md) · [forense 27/10](2026-10-27_clase7-analisis-forense.md) · [Lab 4 03/11](2026-11-03_lab4-adquisicion-dd-guymager-e-informe-pericial.md) y [05/11](2026-11-05_lab4-analisis-forense-sleuthkit-autopsy-caso-rrhh.md) · [cierre 10/11](2026-11-10_cierre-trimestre-repaso-lab4-y-formato-examen.md) · [repaso 17/11](2026-11-17_repaso-simulacro-formato-examen-y-que-estudiar.md) · [corrección del simulacro 24/11](2026-11-24_simulacro-correccion-en-clase.md)

Este resumen está organizado por tema y, dentro de cada uno, por tarea o herramienta. Si el audio y el PDF del profesor se contradicen, gana el PDF; si el PDF y lo dicho **en directo sobre el propio simulacro** se contradicen, gana lo dicho en directo (caso del SAI, abajo).

## 1. Formato del examen

> [!important] Confirmado el 10/11, 17/11 y 24/11
> - **Test de 15 preguntas, sin penalización** ("no penalizo nunca": contesta siempre).
> - **Preguntas cortas de 3-4 líneas** ("si ya me lo cuentas en 4 líneas, no me pongas 8"). Busca palabras concretas, no redacción.
> - **Bloque de interpretar comandos o salidas:** te dan el comando o su salida y preguntan qué hace. **Se leen, no se escriben ni se memorizan parámetros.** Es el bloque que más puntúa.
> - Simulacro de referencia (no puntuó): **60 min, sin ordenador, sobre 10** = test 15×0,2 = 3 + cortas 3×1 = 3 + interpretación 4×1 = 4.
> - **Examen de mayo:** presencial, **10 temas**, mismo formato con más comandos y cortas. Hay modelos A y B, y 2-3 hojas para responder. Hay ordinaria (incluye la continua) y extraordinaria (solo examen).
> - **Jamás escribas "encriptar":** −0,25 por aparición. Se dice **cifrar / descifrar**.

> [!warning] Aviso para el 2.º trimestre
> En Ciber o en SAD (no precisó cuál) habrá que **saber dibujar la criptografía asimétrica** (probablemente firma o autenticación). Está pendiente.

## 2. Tema 1 · Qué se protege y dónde falla

### 2.1 Pilares
| Pilar | Idea | Se rompe con | Se demuestra con |
|---|---|---|---|
| **Fiable** | El sistema hace lo que debe, sin fallos | Un proceso que tumba el equipo a ratos | Logs y alertas de recursos |
| **Confidencial** | Solo lo ve quien debe | Escuchar tráfico sin cifrar | Una captura del dato donde no debía |
| **Íntegro** | Nadie lo cambia sin que se note | Modificar un fichero | El **hash** ya no coincide |
| **Disponible** | Está cuando hace falta | DoS, ransomware | No responde |

> [!important] Trampas
> - **Fiabilidad ≠ disponibilidad** es la pregunta trampa. En el simulacro, "el pilar que añade el temario a la tríada" era **fiabilidad**; el propio profesor admitió que es arbitrario ("lo he sacado del temario"), así que contesta lo que pide el enunciado.
> - **Autenticidad y no repudio** son complemento: **no están en el material del Tema 1** (PDF). Tu "apoyar con no repudio" vale como extra.
> - "Pilares" aquí son estas cuatro propiedades, no hardware/software/datos.

### 2.2 Vulnerabilidad, amenaza y riesgo (pregunta segura)
| Término | Es | Ejemplo |
|---|---|---|
| **Vulnerabilidad** | Fallo o debilidad ("puerta mal cerrada") | vsftpd 2.3.4; puerto 22 abierto a todos |
| **Amenaza** | Lo que puede aprovecharla (atacante, malware, incendio) | Bots haciendo fuerza bruta |
| **Riesgo** | **Probabilidad** de que se materialice y su impacto | Alto si además la contraseña es débil |

El profesor busca literalmente la palabra **"probabilidad"** en el riesgo. **El fallo se arregla; el riesgo se gestiona.** Una vulnerabilidad sin publicar ni parche es un **día cero (0-day)**.

### 2.3 CVE y CVSS
- **CVE:** identificador único `CVE-año-número`. **CVSS:** gravedad de **0 a 10** (rojo/amarillo/verde), calculada a partir de un vector.
- Se consultan en el **NVD** (nvd.nist.gov) y **CVE Details**. Cuidado con Exploit-DB como fuente ("llena de vulnerabilidades para *script kiddies*").
- **No hay que memorizar CVE ni el vector** (`AV:N/AC:L/PR:N/UI:N`): hay que saber **buscarlos y leer la nota** (9.8 = crítico: grave y fácil de explotar).
- Cómo se monta un CVE: se reporta en privado al fabricante → una CNA/MITRE le da número (en España, **INCIBE**) → el NVD calcula el CVSS.
- Ejemplos de la clase: EternalBlue CVE-2017-0144 (8.1, SMBv1, origen de WannaCry), PwnKit CVE-2021-4034, Log4Shell CVE-2021-44228 (10), vsftpd 2.3.4 CVE-2011-2523 (9.8).

### 2.4 Herramientas del trimestre (qué hace cada una)
```bash
nmap -sV scanme.nmap.org     # puertos abiertos + servicio + VERSIÓN exacta (la versión se busca luego en el NVD)
nmap -sn 192.168.1.0/24      # descubrir equipos de la red
```
- **Flujo de auditoría:** `nmap -sV` da la versión → se busca en NVD/CVE Details → lista de CVE ("media auditoría").
- **Metasploit** automatiza el uso de exploits a partir de un CVE; **OpenVAS/Nessus** son escáneres de vulnerabilidades conocidas **sin explotar**; **Hydra** prueba usuario/contraseña en vivo contra un servicio (ataque *online*). En clase se configuraron y se vieron en laboratorio aislado y con permiso; lo que se examina es **entender qué hacen y cómo te proteges** (parchear o mitigar), no el procedimiento operativo.
- **Un auditor** es un atacante **con permiso por escrito y con informe**.
- **Error de laboratorio más repetido:** máquinas en red **NAT en vez de puente/host-only**; si una sale con `10.0.2.x` y la otra con `192.168.1.x`, no se ven. (09/10)

### 2.5 Amenazas (1.5) — "lo gordo"
Se clasifican por **origen** (natural, física, humana), **intención** (accidental o deliberada) y **procedencia** (interna o externa). La más común es el **malware** (virus, gusano, troyano, ransomware, spyware). La que más se olvida: la **interna y la del descuido**. **Bug bounty:** reportar legalmente a la empresa (HackerOne, Bugcrowd); distinto del mercado gris (Zerodium) y del negro: lo que cambia es **a quién se lo das y con qué permiso**. (El PDF dice que **bug bounty, precios de Zerodium y Pwn2Own se pueden dejar**.)

## 3. Tema 2 · Seguridad física, CPD y SAI

- **La física va primero:** si alguien se lleva el disco, el cifrado del sistema no sirve. Un portátil sin protección en BIOS se lee con un *live USB*. Medidas: cifrado de disco, bloquear el arranque por USB, MDM con borrado remoto.
- **Ingeniería social física:** hacerse pasar por técnico (chaleco, mono azul) para que te dejen entrar.
- **CPD:** edificio con **control de acceso trazable** (tarjeta + biometría + cámaras), **extinción por gas** (no agua), **climatización** y **varias acometidas eléctricas**. Hay **tradicional** y **modular** (contenedores prefabricados).

**Tier I-IV: mide la disponibilidad (los nueves) Y la redundancia** (nodos, doble acometida). Funciona como una certificación.
| Tier | Redundancia | Caída máx. al año (aprox.) |
|---|---|---|
| 1 | Ninguna | ~29 h (99,67 %) |
| 2 | Parcial | sin confirmar |
| 3 | Doble acometida, tolera mantenimiento | ~1,6 h |
| 4 | Tolerante a fallos | ~26 min (99,995 %) |

> [!warning] Cifra del audio que no cuadra
> El 17/11 dijo que un 99,99 % serían "unas 2 horas" paradas al año. **Son ~53 minutos.** Quédate con la idea: más nueves = menos tiempo caído.

**SAI (UPS):** batería que mantiene el equipo si falla la luz, para evitar una caída brusca y dar tiempo a apagar o a que arranque un generador.
| Tipo | Qué hace | Uso |
|---|---|---|
| **Offline / stand-by** | Salta a batería al cortarse (pequeño salto) | PC doméstico |
| **Línea interactiva** | Además regula subidas y bajadas | Servidor pequeño |
| **Online / doble conversión** | Corriente constante, sin salto | CPD pequeño |

Jerarquía de respaldo: regleta → SAI (segundos/minutos) → **grupo electrógeno** (horas/días). Casos: incendio de OVH en Estrasburgo (empezó en un SAI), British Airways (fallo de alimentación).

> [!warning] Dimensionar el SAI: fuente contradictoria
> Orden de fuentes: audio 17/11 ("no entra") → PDFs del 25/11 ("sí entra") → **corrección en directo del simulacro (24/11): el profesor dijo que esa pregunta "se le coló", que no se hizo la práctica y que "desaparecerá"**. Gana lo último: **no lo des por examinado**, pero cuesta poco repasarlo (`VA = vatios / 0,6` y +20-30 % de margen).

El PDF dice que de este tema entran **2.2 y 2.3 enteros** ("pocas páginas"); el audio decía "por encima".

## 4. Tema 3 · Criptografía, contraseñas y copias

### 4.1 Cifrar, hashear, codificar
Regla rápida del profesor: ¿se deshace **sin** clave? → **codificar** (Base64, no protege nada). ¿**No** se deshace? → **hashear**. ¿Se deshace **con** clave? → **cifrar**.

| Familia | Clave | Vigentes | Rotos o viejos |
|---|---|---|---|
| **Simétrica** | **Una** clave cifra y descifra; rápida | **AES**, ChaCha20 | DES, 3DES, RC4 |
| **Asimétrica** | **Par** (pública + privada); además firma | RSA, curva elíptica, Diffie-Hellman | — |
| **Hash** | **No cifra**; sin vuelta atrás; tamaño fijo | SHA-256, SHA3, bcrypt/Argon2 (contraseñas) | **MD5, SHA-1** (colisiones) |

> [!important] Errores que el profesor señaló en tus listas
> - **El hash no es un tipo de cifrado.** Tampoco lo es Base64.
> - En el simulacro, "el algoritmo roto" era **MD5**. Los rotos de cifrado simétrico son **DES y RC4**; **AES está bien**.
> - El audio del 17/11 describió la asimétrica con "la misma clave cifra y descifra": eso es la **simétrica** (lapsus). Asimétrica = par de claves.

**Principios:** **Kerckhoff** (la seguridad está en la clave, no en ocultar el algoritmo) y **Shannon** (cuanto menos se reutiliza una clave, mejor; *one-time pad* = clave aleatoria, tan larga como el mensaje y de un solo uso). **HTTPS:** el servidor manda su certificado con la clave pública, el cliente cifra con ella una clave de sesión simétrica y el resto va por simétrica. **Firmar:** hash del documento cifrado con la **clave privada**; cualquiera lo verifica con la pública (autenticidad y no repudio). **Ransomware:** usa el cifrado contra ti (disponibilidad e integridad); la defensa es la **copia**.

### 4.2 Contraseñas
| Sistema | Dónde se guarda | Huella |
|---|---|---|
| Linux | **`/etc/shadow`** (`/etc/passwd` guarda los usuarios) | `$6$` = SHA-512 con sal; `$y$` = yescrypt (Kali actual) |
| Windows | SAM | NTLM |
| WordPress | Base de datos | phpass `$P$` / bcrypt |

- **Sal (*salt*):** valor aleatorio añadido **antes** de hashear. Hace que dos contraseñas iguales den hashes distintos e **inutiliza las rainbow tables**. (Lo que impide ir hacia atrás es el hash, no la sal.)
- **Cómo se roba:** filtración de BD, phishing, malware/keylogger, captura en red (MITM), acceso al equipo, ficheros protegidos (`.zip`, `.pdf`).
- **Cómo se rompe:** no se "descifra", **se adivina probando**: hashea candidatas y compara. **Diccionario** (`rockyou.txt`, 14 millones) o **fuerza bruta**. Es *offline* (sin límite de intentos), por eso una filtración es tan grave.
- **Qué la hace fuerte: la longitud**, no los símbolos. Una frase larga aguanta más que una corta y rara. Cae una contraseña porque **está en el diccionario**, no por ser "floja" en abstracto. Un gestor de contraseñas + **2FA** completan.

```bash
sudo unshadow /etc/passwd /etc/shadow > hashes.txt          # une usuario (passwd) y hash (shadow) para John
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt   # diccionario
john --show hashes.txt                                        # muestra las rotas
john --format=raw-md5 --wordlist=rockyou.txt hash.txt         # hash MD5 suelto
hashid / nth / hashcat --identify                             # identificar el tipo (ninguno es infalible; manda el prefijo)
crunch 4 4 0123456789                                          # genera 10 000 combinaciones (PIN)
```
| Herramienta | Tipo | Identifica el tipo por |
|---|---|---|
| **John the Ripper** | Offline, CPU | Nombre (`--format=raw-md5`) |
| **Hashcat** | Offline, **GPU** (muy rápido) | Número (`-m 0` = MD5, `-m 1000` = NTLM) |
| **Hydra** | **Online**, contra un servicio | — |
| **Ophcrack** | Rainbow tables (Windows) | — |

Para el examen **no hay que saber `-w` ni `--format`: hay que intuir** "está rompiendo un hash MD5 con esta wordlist". Hashcat **no** rompe yescrypt; John sí. Regla de `john --test`: **número alto de intentos/s = hash rápido = débil**.

### 4.3 Copias
- **Regla 3-2-1:** **3 copias** (el original + 2), en **2 soportes distintos**, **1 fuera del sitio** (nube, S3, casa de otro). Variante 4-3-2-1 solo mencionada.
- **Tipos:** completa, incremental (solo lo cambiado desde la última copia; restaurar necesita la cadena), diferencial (desde la última completa).
- **Qué NO es una copia (cualquier par vale):** un **RAID** (protege de que falle un disco, no de borrar un fichero), **sincronizar con la nube** (replica también el borrado o el cifrado del ataque) y **una copia que nunca has restaurado** ("la que no se prueba, no existe": la favorita del profesor).
```bash
rsync -av ~/Documentos/ /media/backup/Documentos/      # -a conserva permisos; solo pasa lo nuevo
0 22 * * * rsync -a ~/Documentos/ /media/backup/Documentos/   # línea de crontab: cada día a las 22:00
gpg -c fichero.tar.gz       # cifrar con clave (simétrico) → .gpg      |   gpg -d fichero.gpg  → descifrar
```
(`gpg` y `rsync`+`cron` del Lab 3 no se hicieron en clase: quedaron para casa; la guía los incluye en "interpretar".) El PDF dice que de este tema entran **3.2, 3.3 y 3.4**, y que la lectura ligera es la **3.5**; el audio decía que la 3.4 era "4 puntitos".

## 5. Tema 4 · Análisis forense

### 5.1 Método
- **Cuatro fases:** **identificación → adquisición → análisis → documentación (informe)**.
- **Nunca se trabaja sobre el original:** se hace una **imagen bit a bit** (ocupado **y libre**), se calcula su **hash** (MD5 **y** SHA-256 a la vez) y se trabaja sobre **copias**. El original se **bloquea contra escritura**.
- **Las evidencias son frágiles:** abrir un fichero cambia su fecha de último acceso; apagar el equipo destruye la RAM. Adquisición **en frío** (apagado) o **en caliente** (si el disco está cifrado o para capturar RAM; el hash "no funciona bien" en vivo).
- **Orden de volatilidad (RFC 3227):** registros/caché de CPU → **RAM** → estado de red (conexiones, rutas, ARP) → procesos → **disco** → logs remotos → soportes físicos.
- **Cadena de custodia:** registro de **quién tocó la prueba, cuándo y dónde**. Si se rompe, la prueba no vale. El **hash antes y después** prueba que la copia es idéntica.
- **Regla del perito:** no se afirma que "una persona" hizo algo; se dice que **"desde ese equipo/usuario se hicieron X acciones"**. Solo se afirma lo que se puede probar. **Principio de Locard:** toda acción deja huella.
- **Estándares (solo resumen básico):** RFC 3227, ISO/IEC 27037, NIST (el profesor sigue siempre NIST), UNE 71505/71506 (número exacto sin confirmar). **Dejar:** estándares de memoria, detalle de Torres de Hanói (PDF).

### 5.2 Herramientas y comandos
```bash
sudo losetup -r -f --show disco.img            # enlaza la imagen en SOLO LECTURA (-r) como /dev/loop0 (no monta el sistema de ficheros)
sudo dd if=/dev/loop0 of=imagen.dd bs=4M status=progress   # copia bit a bit (if = entrada, of = salida, bs = bloque)
sha256sum imagen.dd ; sha256sum disco.img      # los dos hashes deben coincidir
sudo guymager                                   # alternativa gráfica: crea .E01 + .info con MD5/SHA-256
sudo losetup -d /dev/loop0                      # soltar el disco al terminar
fls -r imagen.dd            # lista todo   |   fls -r -d imagen.dd  → solo BORRADOS (* = borrado)
icat imagen.dd <inodo> > recuperado.txt        # recupera un borrado (¡olvidar el > es el fallo típico!)
fls -r -m / imagen.dd > cuerpo.body ; mactime -b cuerpo.body | less   # línea temporal
foremost -i imagen.dd -o carved                 # tallado de ficheros por su firma
file sospechoso ; strings imagen.dd | grep -i CLAVE   # extensión falsa / texto suelto
```
- **`conv=noerror,sync`:** si hay un error de lectura, que siga copiando.
- **Autopsy** es la interfaz gráfica de **Sleuth Kit**: lo que hace Autopsy lo hacen `fls`, `icat`, `mactime`. En el examen solo entra **como concepto** (línea temporal, borrados, metadatos); no se pide analizar nada.
- Otras: **Volatility** (RAM), **PhotoRec/Recuva** (recuperación), **CAINE** (distro forense, la favorita del profesor), **EnCase/FTK** (suites comerciales). "Nunca me fiaría de una extensión": un `.jpg` puede ser un script.
- **Las cuatro preguntas del caso RRHH:** ¿hubo acceso no autorizado, dónde y cuándo? ¿se dejó algo? ¿se intentó ocultar algo? ¿se llevaron información y en qué orden?
- **Informe pericial:** datos y objeto → **resumen ejecutivo (5-6 líneas)** → metodología y estándar → cadena de custodia → **hallazgos con su evidencia** (qué, cuándo, con qué herramienta, sobre qué imagen, con qué hash) → conclusiones → anexos. Lenguaje claro y documentar desde el minuto 0. **No se pide hacer forense ni informe en el examen.**

## 6. Los cuatro de "interpretar" que salen seguro (PDF y simulacro)

| # | Comando o salida | Qué hay que saber leer |
|---|---|---|
| 1 | `nmap -sV` | Puerto, servicio y **versión**; detectar `vsftpd 2.3.4` y buscarla en el NVD. Qué hacer: **actualizar** y mientras tanto **restringir el acceso** |
| 2 | `unshadow` + `john --wordlist=rockyou.txt` | `unshadow` junta passwd y shadow en un único fichero que John lee. Caen las contraseñas **que están en el diccionario**; la larga y aleatoria no |
| 3 | `dd if=… of=…` + `sha256sum` antes y después | Copia exacta; los hashes coinciden = integridad |
| 4 | Ficha CVE/CVSS (9.8) | **Crítico**; herramienta: Metasploit (explotar) u **OpenVAS/Nessus** (escanear); protección: **contener/mitigar primero** (cerrar puerto) y **parchear** después |

La guía añade `gpg -c` y `rsync`+`cron` más **probar la restauración**. `losetup -r` y `openssl enc` aparecen en la práctica, pero el PDF no los cita: valen como ejercicio.

## 7. Qué estudiar por apartado (PDF del 25/11)
| Tema | Apartados | Notas |
|---|---|---|
| 1 | **1.2** y **1.5** ("lo gordo"), **1.3** (poco), **1.4** (es forense; con el Tema 4) | "A fondo" y Entrenamientos, fuera |
| 2 | **2.2** y **2.3 enteros** | "A fondo": ignorar |
| 3 | **3.2, 3.3, 3.4** (3.5 ligera) | "El tema que más entra" |
| 4 | **4.2, 4.3** (resumen), **4.4** (por encima) | Forense solo conceptual |

## 8. Trampas y fallos del simulacro (24/11)
| Pregunta | Respuesta oficial | Matiz del profesor |
|---|---|---|
| Pilar que añade el temario | b) **fiabilidad** | Arbitrario; contesta lo que pide el enunciado |
| Vulnerabilidad sin parche | b) **día cero** | — |
| CVE vs CVSS | CVE = nombre; CVSS = nota 0-10 | CVSS mide peligrosidad, no solo intensidad |
| Fuente de consulta | b) **NVD del NIST** | Cuidado con Exploit-DB |
| Dimensionar el SAI | b) ÷ 0,6 → VA | **Se coló; desaparecerá** |
| Algoritmo roto | c) **MD5** | DES y RC4 también; AES no |
| Dónde están los hashes en Linux | **`/etc/shadow`** | Distractores: `/etc/passwd`, `/etc/hosts`, `~/.bashrc` |
| Regla 3-2-1 | 3 copias, 2 soportes, 1 fuera | "3 copias" = la original + 2 |
| Qué NO es copia | c) backup **restaurado para probarlo** | Un RAID es "discos en espejo", no copia |
| Adquisición forense | b) copia bit a bit + hash | Lo que falta: **bloquear el disco en escritura** |

**Cómo corrige las cortas:** busca palabras ("**probabilidad**" para el riesgo). Eva no cae porque **no está en el diccionario**, no (solo) por "robusta". Lo que hace fuerte una contraseña: **longitud**.

## 9. Pendiente y sin confirmar
- **Dibujo de criptografía asimétrica:** anunciado para el 2.º trimestre, sin precisar si en Ciber o SAD.
- **Peso exacto de cada bloque** en el examen real de mayo: sin confirmar.
- **Caso práctico:** el audio decía "una instrucción con una herramienta que hay que leer" y las diapositivas dicen "un escenario (log, imagen, CVE) que hay que interpretar" (p. ej. un `auth.log`). **Prepara las dos.**
- **No recibidos:** el enunciado del caso RRHH y la "solución del profesor", los retos Windows 7 (Forense 1-3, opcionales) y el vídeo con la solución del Forense 3. La nota de la actividad forense la tiene el profesor sin subir.
- **Sin confirmar** (audio confuso): el "1.8" que mencionó (no existe), la segunda ubicación de contraseñas, el comando de hash "de los 5 o 6", el número UNE exacto y "formato E01 vs S01".
- **2.º trimestre** (PDF del 10/11): "ataques y defensa de redes" (el "phishing" del audio queda sin confirmar); más teoría y laboratorios más explicados.
