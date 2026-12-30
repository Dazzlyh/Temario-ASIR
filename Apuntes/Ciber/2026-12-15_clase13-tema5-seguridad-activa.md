---
asignatura: Ciberseguridad
fecha: 2026-12-15
tema: "Clase 13 · Tema 5, seguridad activa: cuatro frentes de ataque, sus defensas, antivirus, cortafuegos, IDS/IPS, actualizaciones y redes públicas"
fuente: transcripción de la clase (1 h, `15-12-2026`) + diapositivas `CIBER_Clase13_diapositivas.pdf` (19 págs.) + puntos anotados por Dani. El PDF manda sobre el audio.
---
# Ciber · Clase 13 (15/12) · Tema 5: Seguridad activa

> Anterior: [Lab 5 (10/12)](2026-12-10_lab5-shell-reversa-concepto-y-dos.md) · Trimestre: [Presentación (01/12)](2026-12-01_clase11-trimestre2-presentacion.md) · Profesor: Damián Sualdea Soy

El profesor la numera como **clase 13** (es la sesión 14 contando la presentación).

> [!important] La idea del tema en una línea
> **Seguridad activa** = medidas para **prevenir, detectar y frenar** un ataque mientras ocurre. **Por cada forma de atacar hay una defensa** (diap. 2 y 19).

## 1. Los cuatro frentes y su defensa (diap. 4 y 10: «lo que hay que llevarse»)

| Frente | Qué es | Cómo se defiende |
|---|---|---|
| **Malware** | Programas maliciosos: virus, gusanos, troyanos, *ransomware*, *spyware* | Antivirus, no abrir lo que llega, sistema actualizado |
| **Ingeniería social** | No se ataca la máquina, se **engaña a la persona** (*phishing*) | Mirar la URL, **doble factor**, desconfiar del enlace |
| **Denegación de servicio** (DoS / DDoS) | Tumbar un servicio saturándolo | Límites de conexión, filtrado, mitigación |
| **Ataques de red** (*man-in-the-middle*) | Colarse en medio del tráfico y escucharlo | **Cifrado** (HTTPS/SSH), **VPN** en redes ajenas |

En Ciber se ven los ataques y **se nombran** las defensas; montarlas se hará sobre todo en **SAD** (lo dijo el profesor).

## 2. Cómo funciona cada ataque (a nivel de concepto)

### Malware y la shell reversa (diap. 5)

- **La víctima llama al atacante** (por eso «reversa»): ejecuta un fichero y la conexión **sale** de ella hacia un equipo que está a la escucha.
- **Por qué funciona:** las reglas del cortafuegos suelen mirar lo que **entra**, no lo que sale.
- Un ejecutable puede hacer algo legítimo y **llevar además código malicioso**. Por eso se comprueba el **hash** contra el que publica la fuente oficial.
- Ya se practicó en el [Lab 5](2026-12-10_lab5-shell-reversa-concepto-y-dos.md).

> [!note] ¿Es malware la shell reversa?
> El profesor dijo las dos cosas: que una shell reversa **«no es malware»** y que la había metido en el apartado de malware aunque «no hicimos malware». La diapositiva 5 la pone en **Malware**. *Precisión mía:* la shell reversa es una **técnica de conexión**; el **ejecutable que se la cuela a la víctima** sí es malware (un troyano), y así lo marcaron muchos motores cuando lo subió a VirusTotal.

### Ingeniería social (diap. 6)

- El caso más conocido es el ***phishing***: una **web falsa** que imita un inicio de sesión. La víctima teclea su clave, el atacante la recibe y la **redirige a la web real**, así que ni se entera.
- **La máquina no tiene ningún fallo: falla la persona.** No se arregla con parches.
- **Mirar la URL no basta:** hay dominios con **letras de otros alfabetos** (una «е» cirílica es casi idéntica a la «e» latina). Se conocen como ataques **homógrafos** (*nombre mío*) y se relacionan con **Punycode**, la forma de escribir esos dominios en ASCII.
- **Qué ayuda:** doble factor, **entrar desde marcadores** propios y un **gestor de contraseñas**.

### Denegación de servicio (diap. 7)

- **Ni entra ni roba: ataca la disponibilidad** (de la tríada confidencialidad, integridad, disponibilidad). El usuario legítimo se queda sin respuesta.
- El ejemplo de la diapositiva: miles de paquetes **SYN** contra un servidor web (puerto 80), con `hping3`, lo del laboratorio.
- **DoS:** desde un solo origen; se puede bloquear esa IP. **DDoS:** distribuido, desde muchos; bastante más difícil.
- **LOIC** (*Low Orbit Ion Cannon*): herramienta de pruebas de estrés, de código abierto, conocida por usarse en ataques coordinados. Usarla contra un tercero es **ilegal**.

### Man-in-the-middle (diap. 8)

- El atacante **se pone entre la víctima y el router**: todo el tráfico pasa por él y, **si va sin cifrar, lo lee entero**.
- Técnica vista: **ARP spoofing** (envenenar la tabla ARP para hacerse pasar por el router). Herramientas citadas: **Ettercap**; **Caín y Abel** (antigua, de Windows).
- **Punto de acceso falso** (un «Starbucks Free» sin contraseña): quien se conecta manda el tráfico a través del atacante. **WiFi Pineapple** es un dispositivo que lo trae preparado.

> [!note] HTTPS y MITM
> La diapositiva condiciona la lectura a que **vaya sin cifrar**. En el audio dijo que con HTTPS «se pueden hacer bastantes historias». *Precisión mía:* ponerse en medio **no descifra HTTPS por sí solo**; hacen falta engaños añadidos (certificado falso que la víctima acepta, forzar HTTP). Y el candado **no dice que la web sea de fiar**: una web de *phishing* también puede tener HTTPS.

## 3. Herramientas: preventivas y paliativas (diap. 11, apartado 5.3)

**Preventivas:** evitan el ataque. **Paliativas:** limitan el daño.

| Herramienta | Qué hace | Ejemplos de la diapositiva |
|---|---|---|
| Antivirus | Detecta el programa malicioso | ClamAV, Defender |
| Cortafuegos | Decide qué entra y sale | nftables, pfSense |
| IDS / IPS | Detecta (y bloquea) | Snort, Suricata |
| Copias | **La última red** | rsync, Veeam |

*Clasificación mía:* cortafuegos e IPS actúan como preventivas y las copias son claramente paliativas; la diapositiva no asigna cada una.

### Antivirus, por dentro (diap. 12)

- Compara lo que llega con su **lista de malware conocido** y **vigila cómo actúa**. Si coincide, a **cuarentena**; si está limpio, pasa.
- Detecta por **firma** (lo ya conocido; por ejemplo, el hash) y por **comportamiento** (lo que actúa raro, aunque sea nuevo).
- ***Sandbox*:** entorno aislado donde se ejecuta el fichero sospechoso para observar qué hace.
- **VirusTotal:** analiza un fichero con muchos motores a la vez. Que algunos no lo marquen **no significa que esté limpio**.
- La firma sola es frágil: basta un cambio en el fichero para que el hash ya no coincida. Por eso importa el comportamiento.
- Productos citados: ClamAV, Windows Defender, Bitdefender, ESET, Malwarebytes.

### Cortafuegos, por dentro (diap. 13)

- **Deja pasar solo lo que sus reglas permiten**; lo demás lo para. Ejemplo: entra web (**443**), se bloquea telnet (**23**).
- Hay que controlar **lo que entra y lo que sale**.
- En AWS, el equivalente visto es el **Security Group**.
- Citados: nftables / iptables, UFW, pfSense, OPNsense, Fortinet, Palo Alto. En SAD se practicará con **pfSense**.

### IDS frente a IPS (diap. 14)

| | **IDS** | **IPS** |
|---|---|---|
| Qué hace | Detecta y **avisa** | Detecta y **bloquea** |
| Dónde está | Mira una **copia** del tráfico | **En medio** del tráfico |
| El tráfico | Sigue pasando | Se corta si ve algo raro |

- Software de la diapositiva: **Snort, Suricata, Zeek** y **fail2ban** (este, en el propio servidor).
- Funcionan con **reglas**; pueden dar **falsos positivos**. Sirven para ver los **intentos previos** a un ataque.

> [!note] *Precisión mía*
> **Zeek** es sobre todo un monitor y registrador de red (no bloquea por sí mismo) y **fail2ban** actúa leyendo los **registros** del servidor, no el tráfico.

## 4. La primera defensa: actualizar (diap. 15, apartado 5.4)

1. **El parche que te salva:** la mayoría de ataques entran por un fallo **ya corregido**.
2. **Sistema y aplicaciones:** no solo el SO; también navegador, *plugins* y servicios.
3. **Automatizar** y revisar lo que no se actualiza solo.

- Ejemplo: **WannaCry (2017)** aprovechó un fallo de Windows **parcheado dos meses antes**.
- En empresa: **ventana de actualización** fuera del horario de trabajo (p. ej. de 2 a 4 de la madrugada). Si trabajan 24 h, hay que planificarlo.

## 5. Fuera de casa: redes públicas (diap. 16, apartado 5.5)

1. **Wifi de cafetería:** no sabes quién hay; cualquiera puede escuchar.
2. **Cifrado siempre:** HTTPS y nada de contraseñas en webs sin candado.
3. **VPN** en cualquier red que no controles.
4. **Lo básico:** sin conexiones automáticas (wifi, Bluetooth), sin compartir carpetas, cortafuegos puesto.

## 6. Casos reales (diap. 18)

| Tipo | Caso | Qué pasó |
|---|---|---|
| Malware | **WannaCry · 2017** | *Ransomware* que paró hospitales; 150 países en un día |
| Ing. social | **Twitter · 2020** | Entraron **llamando por teléfono** a empleados |
| DoS | **Mirai y Dyn · 2016** | *Botnet* de cámaras IoT; cayeron Twitter, Spotify y Netflix |

## 7. Laboratorio y estudio

- **Ya hecho:** shell reversa y denegación de servicio, desde el lado del atacante.
- **Lo que viene** (diap. 17): **antivirus**, **estado de actualización** y **qué servicios escuchan** en la máquina. Primero entender el ataque, luego pararlo.
- El profesor mencionó futuras prácticas de una campaña de *phishing* y una demostración de MITM.
- Para el examen: hacer los **simulacros**. Sugirió además AWS Academy, **voluntario y sin nota**.

> [!warning] Solo en entorno propio o de clase
> Todo lo de este tema, contra equipos o redes ajenas sin permiso, es delito.

## 8. Fuera de esta nota y sin confirmar

- **No incluyo** cómo construir, camuflar o desplegar ninguno de los ataques (incluido lo que se comentó sobre esquivar antivirus).
- Los comentarios de actualidad del inicio (una brecha en una pasarela de pago y un fallo en el servidor web de Microsoft) se oyen mal y **no los he verificado**.
- **Fechas de los próximos laboratorios:** no se concretan en esta clase.
