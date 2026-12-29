---
asignatura: Ciberseguridad
fecha: 2026-12-01
tema: "Clase 11: presentación del Trimestre 2 (Temas 5, 6 y 7), Actividad 2, calendario y cómo se aprueba. Sin temario nuevo"
fuente: transcripción de la clase (55 min, `01-12-2026`) + diapositivas `CIBER_Clase11_diapositivas.pdf` (16 págs.). En cada punto, el PDF manda sobre el audio.
---
# Ciber · Clase 11 (01/12) · Presentación del Trimestre 2

> Anterior: [Lab 4 parte 2 (05/11)](2026-11-05_lab4-analisis-forense-sleuthkit-autopsy-caso-rrhh.md) · Siguiente en el repo: [Lab 5 (10/12)](2026-12-10_lab5-shell-reversa-concepto-y-dos.md) · Profesor: Damián Sualdea Soy
> Base del trimestre anterior: [Resumen del primer trimestre](2026-12-20_resumen-primer-trimestre.md)

Es una clase **sin temario nuevo** (lo dice la propia diapositiva 2): el profesor cuenta qué viene, cómo se organiza el trimestre y qué pide la Actividad 2. Adelanta también ideas de los Temas 5-7 para que se vea el hilo. El 1 de diciembre de 2026 es **martes**, que cuadra con el día de clase de Ciber.

> [!important]
> - **Examen presencial de mayo: obligatorio, 5 sobre 10 para aprobar.** Las actividades y los test **suben nota, pero solo si el examen está aprobado**. Esto no cambia respecto al trimestre 1 y el examen de mayo incluye todo el curso (diapositiva 3: «nada de esto se olvida»).
> - **Actividad 2: individual, 3 puntos, se entrega el 8 de febrero.**
> - **Test del campus: medio punto cada uno.** No dejarlos para el final.
> - **Simulacro del Trimestre 2: 23 de febrero, no puntúa** (sirve para ver cómo se llega al examen).
> - **Martes 8 de diciembre: festivo, no hay clase.** El Tema 5 se da entero el **15 de diciembre**.

## 1. Calendario del trimestre

Martes = clase, jueves = laboratorio (diapositiva 13).

| Fecha | Qué |
|---|---|
| Jue 3 dic | Laboratorio: puesta a punto de las máquinas y lo que quedó suelto del trimestre 1 (diap. 14) |
| Mar 8 dic | **Festivo, sin clase** (puente del 6-8 que UNIR libra; la diapositiva dice que es el único martes festivo de todo el curso) |
| Mar 15 dic | **Tema 5 entero** (seguridad activa) |
| Mar 12 y 19 ene | Tema 6: tráfico (Wireshark) y wifi |
| Mar 26 ene | Tema 6: servicios + **explicación de la Actividad 2** |
| Jue 14 y jue 28 ene | Laboratorios donde se practica la Actividad 2 (con el material del foro) |
| Lun 8 feb | **Entrega de la Actividad 2** |
| Mar 2 y 9 feb | Tema 7 (DMZ y VPN) + **corrección** de la Actividad 2 |
| Mar 16 feb | Repaso de los Temas 5, 6 y 7 |
| Mar 23 feb | **Simulacro del Trimestre 2** |

> [!note]
> El 8 de febrero de 2027 cae en lunes, no en martes ni jueves: la entrega no coincide con un día de clase. Los laboratorios van «cada 15 días» (dijo en directo), pero la diapositiva solo fija el 3 de dic y el 14 y 28 de ene (ver «Sin confirmar»).

## 2. Lo que ya se tiene (Trimestre 1)

El profesor recuerda que el primer trimestre es la base y que el examen de mayo lo incluye entero.

| Tema | Lo que se montó |
|---|---|
| 1 · Pautas de seguridad | Los cuatro pilares y el «fallo con nombre» (CVE) |
| 2 · Seguridad física | El sitio, los Tier y el SAI |
| 3 · Seguridad lógica | Cifrar, romper contraseñas y la regla 3-2-1 |
| 4 · Análisis forense | Copiar el disco, analizarlo y el informe |

Cuatro preguntas de calentamiento (diapositiva 4), por si hicieron el simulacro en casa:

1. ¿Qué diferencia una **vulnerabilidad** de una **amenaza**?
2. ¿Qué hace fuerte una **contraseña**? (longitud: una frase larga gana a una corta con muchos símbolos; lo vimos con `crunch` y el tamaño de los diccionarios)
3. ¿Qué dice la **regla 3-2-1** de las copias?
4. ¿Por qué se **hashea un disco antes y después** de copiarlo?

Recordatorio de palabra prohibida: en el examen de Ciber se escribe **cifrar/descifrar**, nunca «encriptar» (penaliza).

## 3. Idea general del Trimestre 2

«De **defenderse** a **montar la red segura de una empresa**» (diap. 6). El trimestre pasa **del ordenador suelto a proteger la red entera**. Es **más práctico y técnico**, con herramientas concretas de Kali; el profesor aclara que «técnico» no quiere decir «complicado». Carga de trabajo «más o menos como la anterior, o algo menos» (dijo en directo).

Diferencia con SAD, según el profesor: en Ciber se montan **herramientas pequeñas y concretas** (por ejemplo un IDS con Snort, una VPN con WireGuard); en SAD se ven **marcos completos** (un firewall completo, alta disponibilidad).

### Tema 5 · Seguridad activa (15 dic)

*Clasificar lo que te puede caer encima y pararlo.*

1. **Los ataques**: malware, ingeniería social y denegación de servicio (DoS; DDoS cuando es distribuido).
2. **Las defensas**: antivirus, cortafuegos y herramientas que previenen y mitigan (por ejemplo, un sistema de detección de intrusiones).
3. **Mantener al día**: actualizar sistemas y aplicaciones («el parche que te habría salvado»).
4. **Fuera de casa**: prácticas seguras en redes públicas (el wifi de la cafetería).

Se verá también, de forma muy rápida, un ataque de **hombre en medio** (*man-in-the-middle*) para que se vea qué puede pasar en una red insegura. No hay procedimiento operativo en esta nota.

### Tema 6 · La red corporativa (12, 19, 26 ene)

*El tema con más chicha práctica, y el de la Actividad 2.* Cuatro bloques:

1. **Ver el tráfico (Wireshark)**: un *sniffer* que interpreta en forma legible lo que va por la red (los paquetes en hexadecimal). Se practica con tráfico **sin cifrar**, para ver cómo se puede atacar «desde dentro», y se aprende a **reconocer en una captura un escaneo y una fuerza bruta**.
2. **Detección automática**: **IDS/IPS** y `fail2ban`.
   - **IDS** (*Intrusion Detection System*): **detecta** y avisa. **IPS** (*Intrusion Prevention System*): además **previene/bloquea**.
   - **Snort**: lee todo el tráfico y lo compara con una base de **reglas** que se ponen a mano; si una regla salta, genera una **alarma** (a un registro, a un SIEM o a un correo) para que la vea el administrador. En clase se usará **como detector**, y un ejemplo que puso es detectar un `ping`.
   - **`fail2ban`**: programa en Python que **bloquea a quien insiste** (por ejemplo, una fuerza bruta): mete a la IP en una «jaula» (*jail*) durante un tiempo tras unos intentos. El ejemplo del audio fue «a partir de 3 intentos, 10 minutos» (**es un ejemplo, no una configuración oficial**).
3. **La wifi**: WEP, WPA2 y WPA3; **por qué el *handshake* de WPA2 se puede romper** y cómo se asegura. Para la Actividad 2, **la captura (`.cap`) la da el profesor**, así que no hace falta tarjeta wifi especial.
4. **Los servicios**: qué escucha, qué versión tiene y **qué CVE arrastra** (`nmap -sV`). Idea del profesor: nunca dar por buena una versión sin comprobar que no figura en un CVE.

### Tema 7 · Acceso remoto y perímetro (2 y 9 feb)

*La frontera: quién entra y por dónde.*

1. **Zonas de confianza**: el cortafuegos como frontera entre lo de dentro y lo de fuera. Se usará **`ufw`**, el cortafuegos «no complicado» de Linux (por debajo trabaja con `iptables`); también se comparará con los *Security Groups* de AWS.
2. **La DMZ** (zona desmilitarizada): dónde va lo que mira a Internet (web, correo) para que **no se mezcle con la red interna**. Idea clave del profesor: **quien viene de Internet solo llega a la DMZ**; la red corporativa solo **sale**, no recibe.
3. **Subred protegida** (*screened subnet*): arquitecturas **débil y fuerte** (uno o dos cortafuegos) y la de **bastión** (diap. 9 y audio).
4. **La VPN**: túnel cifrado para entrar de fuera «como si estuvieras dentro», con **WireGuard**. Plan: montar el servidor en una máquina de AWS, conectar un dispositivo (móvil u ordenador) y ver que **el tráfico sale desde allí**.

Consejo de red doméstica del profesor: que el **router solo dé la línea** y detrás haya un **cortafuegos propio**, para tenerlo todo controlado.

## 4. La Actividad 2

Datos de la diapositiva 12 (**individual, 3 puntos, 8 de febrero**):

- **Qué pide**: monitorización, wifi y pentesting. Herramientas: **Wireshark, aircrack-ng, nmap, CVE y OSINT**.
- **De qué temas sale**: del Tema 6, sobre todo. Cada clave **se ve en clase antes de la entrega**.
- **Dónde se practica**: laboratorios del 14 y el 28 de enero, con el material del foro.
- **El `.cap` de la wifi**: la captura para romper la contraseña la da el profesor; no hace falta tarjeta especial.
- **Misma regla que la Actividad 1**: la última herramienta se ve en clase antes de entregar, con margen.

Lo que **añadió de viva voz** (no está en las diapositivas):

- El trabajo es **~80 % lo que se ve en clase y laboratorio** y **~20 % «suelto»**, para que se investigue (por ejemplo, con IA) cómo hacerlo.
- Habrá un **informe de auditoría** con **estructura dada**; se van poniendo las evidencias.
- **OSINT** (*Open Source Intelligence*: búsqueda sin tocar el servidor del objetivo): consultas de dominios y DNS, **dorking** (buscar con operadores en buscadores), metadatos de ficheros e imágenes (Word, fotos con ubicación) y alguna herramienta de mapeo de relaciones (**Maltego** citada). Los nombres exactos de las herramientas no se oyen bien en el audio.

### Herramientas del trimestre (diapositiva 11; «todas gratis y en vuestra Kali»)

| Herramienta | Para qué |
|---|---|
| **Wireshark** | Ver el tráfico de la red por dentro, paquete a paquete |
| **fail2ban** | Que el servidor bloquee solo al que intenta entrar a lo bruto |
| **aircrack-ng** | Auditar una wifi y demostrar por qué una contraseña corta cae |
| **nmap y WireGuard** | Ver qué servicios escuchan; montar un túnel cifrado para entrar de fuera |

## 5. Tres titulares que se van a entender (diapositiva 10)

| Caso | Qué pasó | Tema |
|---|---|---|
| **WannaCry · 2017** | Un *ransomware* dejó hospitales enteros sin sistemas en un día | Tema 5 |
| **KRACK · 2017** | Se demostró cómo romper el cifrado de casi todas las wifis WPA2 | Tema 6 |
| **Colonial Pipeline · 2021** | Pararon el mayor oleoducto de EE. UU. entrando por una VPN vieja **sin doble factor** | Tema 7 |

> [!important] La moraleja de los tres
> El fallo **no fue la tecnología**: fue **no actualizar, no cifrar bien o no cerrar la puerta**.

Lo que dijo el profesor sobre cada uno:

- **WannaCry**: se propagaba por el **puerto 445** (SMB) y afectó a equipos con la versión antigua del protocolo; con el sistema actualizado no habría funcionado.
- **KRACK**: al corregirse, ya no se repite; igualmente se verá bien la wifi.
- **Colonial Pipeline**: VPN antigua y sin segundo factor; por eso se aprende a montar una VPN correctamente.
- **«Cifrar bien»**: el TLS que hay que tener hoy es el **TLS 1.3**; las versiones antiguas de SSL y TLS se han roto y hay que subirlo todo a 1.3.
- **«Cerrar la puerta»**: no abrir más puertos de los que se usan, y cerrar las que ya no se usan (una VPN antigua olvidada, por ejemplo).

## 6. Trampas y precisiones

> [!warning] Cosas que el profesor dijo o que las diapositivas dicen y conviene tratar con cuidado
> - **WannaCry y «Samba 1.0»**: el profesor dijo «Samba 1.0» y que con «2.0» no habría funcionado. Lo correcto es que usaba **SMBv1** (el protocolo; Samba es la implementación para Linux) y que lo que lo frenó fue el **parche de seguridad de Microsoft y desactivar SMBv1**. *Precisión mía; en el examen conviene dar el término que use el material.*
> - **KRACK vs. romper el *handshake***: la diapositiva 8 dice «por qué el *handshake* de WPA2 se rompe» y la 10 «se demostró cómo romper el cifrado». Son **dos cosas distintas**: KRACK (2017) es un fallo en el *handshake* que se corrigió con parches; lo que hace aircrack-ng en la Actividad 2 es un **ataque de diccionario sobre un *handshake* capturado**, que funciona si la contraseña es corta o débil. *Distinción mía.*
> - **TLS**: dijo que TLS 1.1 y 1.2 «también se reventaron». Lo habitual es que se consideren **obsoletos TLS 1.0 y 1.1** y que **TLS 1.2 siga siendo aceptable bien configurado**. La recomendación del profesor es **TLS 1.3**. *Precisión mía.*
> - **DMZ del router de casa**: dijo que se puede montar «una DMZ» en el router doméstico. En muchos routers esa opción es en realidad **un único equipo expuesto a Internet** (no una red separada), lo que no es lo mismo que la arquitectura del Tema 7. *Precisión mía, sin confirmar con su material.*
> - **Prácticas de ataque**: el profesor insistió en que **no se hagan fuera de un entorno controlado** (laboratorio propio o clase): hay herramientas que detectan los puntos de acceso falsos y es ilegal sin permiso.

## 7. Sin confirmar y cosas que no cuadran

- **Entrega de la Actividad 2**: en el audio dijo primero «a finales de enero» y luego «el 8 de febrero» («la presento el 29 y se entrega el 8»). **Vale el 8 de febrero** (diapositivas 2 y 12). Y la explicación está en el calendario del **26 de enero**, no el «29» que dijo de pasada.
- **Herramientas de la Actividad 2**: la diapositiva 11 dice que **todas las de su tabla** (Wireshark, fail2ban, aircrack-ng, nmap y WireGuard) «son las de la Actividad 2», pero la diapositiva 12 («Qué pide») **solo cita Wireshark, aircrack-ng, nmap, CVE y OSINT**. No queda claro si `fail2ban` y WireGuard entran en la actividad o solo en el trimestre. *Preguntar al profesor o mirar el enunciado del campus.*
- **Calendario de laboratorios**: la diapositiva 13 muestra solo las **clases** (el propio profesor lo admitió en directo). En el audio dudó entre lunes y jueves y se corrigió a **jueves**; también mencionó «el jueves 10». Aquí solo recojo las fechas confirmadas en pantalla (3 dic, 14 y 28 ene). En el repo hay un Lab 5 con fecha 10/12.
- **Alcance de OSINT**: nombres de herramientas (Maltego, *theHarvester*, Shodan, Exploit-DB…) **inferidos de audio muy ruidoso**; no los trato como lista oficial.
- **Rumor sobre la criptografía asimétrica**: el profesor comentó que circulaba la noticia de que un algoritmo en que se basa la criptografía asimétrica se habría «roto» con IA, con ejemplos de repercusión en el HTTPS. **No lo dio por confirmado** («no sabemos si es verdad o mentira»). No lo recojo como hecho.
- **Examen**: la diapositiva solo dice «5 sobre 10 en mayo». No se concretó el formato del examen del Trimestre 2 (queda por ver en el repaso del 16 feb y el simulacro del 23 feb).

## 8. Para llevar a casa

- [ ] Repasar las cuatro preguntas de calentamiento (sección 2).
- [ ] Preparar **Kali encendido** para los laboratorios (el profesor lo pidió para el del jueves 3 de dic).
- [ ] Hacer los **test del campus** según salgan (medio punto cada uno).
- [ ] Comprobar en el campus el enunciado de la Actividad 2 (herramientas, y si pide `fail2ban` y WireGuard).
