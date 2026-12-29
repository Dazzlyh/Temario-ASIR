---
asignatura: Ciberseguridad
fecha: 2026-12-10
tema: "Laboratorio 5: concepto de shell reversa (sin el procedimiento de construcción), denegación de servicio (DoS) y defensas básicas"
fuente: transcripción de la clase (1 h 12 min). Nota parcial: no incluye el procedimiento operativo de creación y despliegue de la puerta trasera (ver aviso más abajo). La clase de presentación del trimestre (01/12) ya está en el repo; si falta alguna otra clase intermedia, queda pendiente.
---
# Ciber · Lab 5 (10/12) · Shell reversa: el concepto, y denegación de servicio

> Anterior: [Repaso del trimestre 1 (17/11)](2026-11-17_repaso-simulacro-formato-examen-y-que-estudiar.md) · Profesor: Damián Sualdea Soy

> [!warning] Aviso: esta nota no incluye el procedimiento operativo del laboratorio
> La clase hace, paso a paso, la creación de un ejecutable con una puerta trasera (payload de conexión reversa), su entrega a la víctima y la conexión resultante. No recojo esos comandos ni esa secuencia (herramienta de creación del payload, puesta en escucha, entrega y ejecución): es un procedimiento operativo de construcción y despliegue de malware, y no lo redacto como apunte aunque el contexto sea un laboratorio académico de ciberseguridad. Lo que sí recojo es **el concepto, por qué funciona y cómo defenderse**, que es lo que entra en el examen (ver la nota del [10/11](2026-11-10_cierre-trimestre-repaso-lab4-y-formato-examen.md): "caso práctico = interpretar, no construir"). Si necesitas el detalle de comandos para el laboratorio, repásalo directamente de la grabación o pregúntaselo al profesor.

Clase de laboratorio, sin teoría previa (el profesor lo avisa al principio). Introduce **las técnicas activas de ataque** del segundo trimestre: hoy, puerta trasera por conexión reversa y denegación de servicio; para la próxima, ingeniería social (web falsa, *man-in-the-middle* con ARP spoofing).

## Lo imprescindible

> [!important]
> - **Entorno:** dos máquinas, **Kali** (atacante) y **Metasploitable** (víctima), en red interna (host-only o similar, para que se vean entre ellas).
> - **La idea de la shell reversa:** en vez de que el atacante entre por un puerto abierto en la víctima (lo que un firewall de entrada bloquea), **la víctima es quien inicia la conexión de salida** hacia el atacante. La salida casi nunca está controlada por el firewall, así que la conexión se completa igualmente.
> - **Por qué hace falta que la víctima ejecute algo:** la puerta trasera no "entra sola"; necesita que la víctima descargue y ejecute un fichero (en la práctica de clase, por un servidor web y `wget`, simulando "pinchar un enlace").
> - **Especificidad de la plataforma:** el payload se fabrica para un sistema y arquitectura concretos (en la clase, Linux x86). El mismo fichero no funciona en Windows o en otra arquitectura; haría falta fabricar uno distinto para cada caso.
> - **Qué consigue, en última instancia:** una conexión de control sobre la víctima. El profesor señala que, a partir de ahí, un atacante real buscaría **persistencia** (que sobreviva a un reinicio) y ocultación, antes de monetizar el acceso (p. ej., cifrando datos para pedir un rescate).
> - **Defensas (lo que de verdad hay que retener):** no ejecutar lo que llega sin verificar, comprobar el **hash** de lo que te descargas contra el que publica la fuente oficial, y mantener el sistema actualizado.

## El concepto de shell reversa

- **Autenticación/autorización de red, en una frase:** un firewall (o un *security group* en la nube) protege sobre todo las **conexiones entrantes**. Las conexiones salientes casi nunca están restringidas, porque un usuario normal necesita poder navegar, descargar correo, etc.
- **La idea del ataque:** si el atacante consigue que la víctima **inicie** una conexión hacia él (en vez de intentar él conectar hacia la víctima), el firewall de la víctima no la bloquea, porque la ve como tráfico de salida legítimo.
- **Qué significa "barra viene en el mismo idioma" (dicho así en clase):** la conexión que llega, una vez establecida, da al atacante una línea de comandos sobre la máquina de la víctima (una *shell*), igual que si estuviera físicamente delante de ella.
- **No es malware "completo":** el profesor distingue entre esto (una puerta trasera puntual, sin persistencia ni ocultación) y lo que sería un malware real, que añadiría arranque automático tras reiniciar y técnicas para esconderse (*rootkit*).
- **Verificación de integridad como defensa concreta:** cuando te descargas un programa de una fuente oficial, esa fuente suele publicar el **hash** del fichero original; comparar el hash de lo que te has bajado con el publicado te dice si el fichero ha sido modificado en el camino.

## Denegación de servicio (DoS)

> [!important] Qué es y qué no es
> Un ataque de **denegación de servicio (DoS)** busca que un servicio deje de responder con normalidad, **saturándolo de peticiones** hasta que no da abasto (o se cae directamente). Ataca la **disponibilidad** (uno de los cuatro pilares del Tema 1), no la confidencialidad ni la integridad.

- **Demostración en clase:** con el servidor web de la máquina víctima ya funcionando con normalidad (comprobado antes con una petición normal y cronometrada), se lanza una inundación de paquetes contra su IP y puerto. El servicio empieza a responder más lento y, llevado al extremo, deja de responder: hay que **reiniciar el servicio** para que vuelva a funcionar.
- **DoS frente a DDoS:** si la inundación viene **de un solo origen**, es DoS; si viene **de muchos orígenes a la vez**, es DDoS (*distribuido*), mucho más difícil de frenar porque no puedes simplemente bloquear una IP.
- **Defensas que cita el profesor:**
  - **Limitación de peticiones (*rate limiting*):** restringir cuántas peticiones por segundo acepta el servidor de una misma IP.
  - **Tiempos de espera (*timeout*) más agresivos**, para no dejar conexiones a medias consumiendo recursos.
  - **`fail2ban`:** herramienta que detecta patrones de abuso (intentos repetidos, picos de tráfico) y **banea automáticamente** la IP de origen durante un tiempo. Mencionada por el profesor como "la que más me gusta", sin entrar en su configuración.

## Lo que viene (anunciado en clase)

- **Próximo laboratorio: ingeniería social.** Dos técnicas, presentadas solo a nivel de concepto (sin hacerlas en esta clase):
  - **Web falsa (*phishing*) con *Ettercap*:** se dirige a la víctima a una página que imita a la real; al introducir sus credenciales, estas quedan capturadas, y a la víctima se le redirige a la página auténtica como si hubiera fallado al escribir la contraseña (para que no sospeche).
  - **ARP spoofing / *man-in-the-middle*:** el atacante envenena la tabla de resolución de direcciones (ARP) de la víctima para hacerse pasar por el router, de modo que todo el tráfico de la víctima pasa primero por el atacante. El profesor aclara que **esto solo funciona en red local** (no en Internet) y que requiere instrucciones previas de preparación antes de poder hacerlo en clase.
- **Avisa expresamente** de que estas técnicas **se le pueden hacer a cualquiera** y que practicarlas fuera de un entorno controlado y con consentimiento no es legal ni aceptable.

## Dudas y cosas sin confirmar

- **Clases intermedias:** la clase de presentación del trimestre (01/12) está en [su propia nota](2026-12-01_clase11-trimestre2-presentacion.md). Si falta alguna otra clase intermedia, no está incorporada a esta nota ni a la numeración.
- **Detalle exacto de `fail2ban` y del *rate limiting*:** mencionados por su nombre, sin configuración ni ejemplo concreto en el audio.
- **Fecha exacta del laboratorio de ingeniería social:** no se dio una fecha cerrada en esta clase.

## Logística y para llevar a casa

- [ ] Repasar el concepto de shell reversa para el examen: **qué problema resuelve** (bypass de firewall de entrada) y **por qué funciona** (la salida no se controla), no los comandos de construcción.
- [ ] Repasar DoS frente a DDoS y las tres defensas citadas (*rate limiting*, *timeout*, `fail2ban`).
- [ ] Si te interesa el procedimiento operativo del laboratorio para practicarlo en tu propio entorno controlado, revísalo tú mismo desde la grabación o el material que entregue el profesor; no está en esta nota.
