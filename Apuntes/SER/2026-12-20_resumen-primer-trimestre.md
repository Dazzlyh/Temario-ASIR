---
asignatura: Servicios de Red e Internet (SER)
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-4: redes y puertos, DHCP, DNS con BIND9, servidor web Apache, HTTPS y gestores de contenidos), con formato de examen y fallos del simulacro
fuente: las 15 notas de clase de SER del 15/09 al 24/11 (transcripciones, guías y diapositivas en PDF, enunciado del simulacro y su corrección oral)
---
# SER · Resumen del primer trimestre

> Notas de origen: [presentación 15/09](2026-09-15_presentacion-modulo.md) · [conceptos de red 22/09](2026-09-22_conceptos-red-puertos-nat.md) · [lab srv1 23/09](2026-09-23_laboratorio-srv1-linux-basico.md) · [TCP/IP 29/09](2026-09-29_modelo-tcpip-en-directo.md) · [DHCP 06/10](2026-10-06_clase4-dhcp.md) · [lab DHCP 07/10](2026-10-07_laboratorio2-dhcp-veth.md) · [DNS 13/10](2026-10-13_tema3-dns-jerarquia-zonas.md) · [zonas y SOA 20/10](2026-10-20_dns-zonas-soa-preparacion-bind9.md) · [lab BIND9 21/10](2026-10-21_laboratorio3-dns-bind9.md) · [correcciones lab 3 y servidor web 27/10](2026-10-27_correcciones-lab3-dns-e-intro-servidor-web.md) · [virtual hosts 03/11](2026-11-03_clase8-dns-actividad1-apache-virtual-hosts.md) · [WordPress 04/11](2026-11-04_laboratorio4-wordpress-php-mariadb.md) · [HTTPS y Moodle 10/11](2026-11-10_clase9-https-certbot-moodle.md) · [repaso 17/11](2026-11-17_repaso-simulacro-dibujos-dns-apache-https.md) · [simulacro 24/11](2026-11-24_simulacro-t1-4-enunciado-y-correccion-actividad1.md)

Si el audio y el PDF se contradicen, gana el PDF; si el temario y el profesor se contradicen, se anota y se da prioridad a lo último que dijo él al corregir el simulacro.

## 1. Formato del examen

> [!important] Confirmado el 17/11 y el 24/11
> - **Simulacro del 24/11:** 60 min, sin ordenador, sobre 10 → **test 15 × 0,2 = 3 puntos**, **3 cortas × 1 (3-4 líneas) = 3**, **4 casos prácticos × 1 = 4**.
> - **Lo que siempre cae en los casos prácticos:** (1) **leer una zona DNS**, (2) **leer un VirtualHost**, (3) **explicar comandos** que te pone "tal cual", (4) **dibujar** el servicio con una breve explicación debajo.
> - **Solo hay dos servicios prácticos: DNS (BIND9) y servidor web (Apache).** DHCP es solo teoría (el DORA y sus conceptos).
> - Tendrás una **hoja con comandos básicos**, impresa por el profesor: no hay que memorizarlos, hay que saber **cuál usar** ("me ha caído virtual host, pues para activarlo es `a2ensite`").
> - Los dibujos se corrigen **por elementos y conexiones, no por el arte** ("con los dibujitos y con los cuadrados me vale"). El PDF pide **un** dibujo: un servidor con Elastic IP que hace de DNS y de web con tres sitios, y un cliente que consulta por nombre, **con leyenda**.
> - **Examen de mayo:** el profesor lo describe como "muy divertido y muy fácil", "practiquillo". No se dio estructura ni nota por parte (sin confirmar).
> - Entra más de lo que se oyó el 17/11: el *handshake* TCP, IPv4/IPv6 y **la autenticación básica en texto plano** (test). Los conceptos de DHCP **también** entran, aunque el audio decía "solo el DORA".

## 2. Tema 1 · Redes: puertos, NAT, TCP/IP (solo test)
- **Puertos** (IANA): **0-1023** reservados (*well-known*), **1024-49151** registrados, **49152-65535** efímeros (los que abre el cliente en cada conexión). Ejemplos: HTTP 80, HTTPS 443, SSH 22, FTP 21, SMTP 25, POP3 110, IMAP 143, DNS 53, DHCP 67/68, MySQL 3306. `ss -tlnp` muestra los que están en `LISTEN`.
- **NAT:** estático (correspondencia fija), dinámico (de un pool de públicas) y **PAT / NAT sobrecargado** (muchas privadas comparten una pública; lo que hace tu router). La IP privada la ves con `ip a`; la pública, hay que preguntarla fuera: `curl ifconfig.me`.
- **Modelo OSI (7 capas) y TCP/IP (4 capas):** en la práctica se implementa TCP/IP. Comandos por capa en `srv1` (interfaz `ens5`): `ip -brief link` (capa 2, MAC), `ip -brief address` (capa 3), `ss -tulnp` (capa 4).
- **TCP vs UDP:** TCP está orientado a conexión (saludo de 3 pasos **SYN, SYN-ACK, ACK**, retransmite; HTTP, FTP, SSH, SMTP); UDP no tiene conexión ni garantías ("tirar piedras"; DNS, DHCP, streaming, VoIP). Pregunta típica de entrevista: "dime protocolos que vayan por UDP". La **transferencia de zona DNS va por TCP** (el profesor lo dejó "a revisar"; sin verificar del todo).
- **IPv4 = 32 bits, IPv6 = 128** (truco suyo: "doblar siempre": 32 → 64 → 128).
- **Contexto (test):** Shodan, ARPANET y la infraestructura física de Internet se comentaron como curiosidad; no se estudian a fondo.

## 3. Tema 2 · DHCP (DORA y conceptos, sin configuración)
- Servicio de capa de aplicación sobre **UDP, puertos 67 (servidor) y 68 (cliente)**; RFC 2131; viene de BOOTP. En Ubuntu 24.04 el cliente **ya no es `dhclient`**: lo hace **`systemd-networkd`**, configurado con **netplan**.
- **DORA:** DHCP**D**iscover (el cliente pregunta si hay un servidor; sale de 0.0.0.0 a 255.255.255.255) → DHCP**O**ffer (el servidor ofrece una IP libre) → DHCP**R**equest (el cliente pide esa IP) → DHCP**A**ck (el servidor la confirma). Otros mensajes: DECLINE, NACK, RELEASE, INFORM.
- **Conceptos:** **ámbito** (direcciones que gestiona el servidor), **rango** (parte que reparte), **exclusión** (IPs del rango que no se asignan), **reserva** (IP fija atada a una MAC), **concesión / *lease*** (cuánto dura la IP). Renovación al 50 % y reenlace al 87,5 %. **APIPA** (169.254.x.x) significa que el DHCP no respondió.
- Tipos de asignación: dinámica con límite, automática ilimitada, estática con reserva.
- `networkctl status ens5` y `sudo netplan ip leases ens5` muestran la concesión actual. **"No hay configuración ninguna"** de DHCP en el examen (el profesor lo dijo expresamente).
- **Errata:** `DHCPRELEASE` **no** es un registro DNS (es un mensaje de DHCP); aparece en el temario entre registros DNS.

## 4. Tema 3 · DNS con BIND9 (lo que más cae)
### 4.1 Jerarquía y resolución
- El DNS traduce **nombres a IP** (y al revés). **Dominio → FQDN** (acaba en punto). **TLD:** genéricos, de país, patrocinados (el detalle va "por encima", test). ICANN gestiona la raíz y los **registradores** venden los dominios. **13 servidores raíz** (`a.root-servers.net`…).
- **Resolución (5 pasos):** caché/hosts local → DNS configurado → servidor **raíz** → servidor del **TLD** (`.net`) → servidor **autoritativo** del dominio. `dig +trace www.unir.net` muestra el recorrido.
- **Servidor principal (`type master`) y secundario**, con **transferencia de zona**. Un servidor **autoritativo** responde por su zona; uno **recursivo** consulta a otros por ti (en el laboratorio: autoritativo sí, recursivo no).

### 4.2 Registros
| Registro | Qué hace | Pista |
|---|---|---|
| **A / AAAA** | Nombre → IPv4 / IPv6 | `@` = el propio dominio de la zona |
| **CNAME** | **Alias**: apunta a **otro nombre**, nunca a una IP | `@` no puede ser CNAME |
| **NS** | Servidor de nombres de la zona | Necesita su propio A (`ns IN A`) |
| **MX** | Correo; el número es la **prioridad** (menor = antes) | Debe apuntar a un nombre **con A propio**, no a un CNAME |
| **TXT** | Texto libre; típico **SPF** (`v=spf1 mx -all` = servidores autorizados a enviar correo; medida de reputación) | |
| **PTR** | IP → nombre (zona inversa) | |
| **SOA** | Cabecera: servidor primario, correo del admin (`admin.dominio.` = `admin@dominio`), **serial**, refresh, retry, expire y TTL mínimo | El serial **sube** en cada cambio (AAAAMMDD + nº) |

### 4.3 Zona directa e inversa (BIND9)
```bash
sudo apt install -y bind9 bind9-utils bind9-dnsutils
sudo nano /etc/bind/named.conf.local     # declarar las dos zonas
sudo named-checkconf                      # silencio = bien
sudo named-checkzone desplegando123.com /etc/bind/db.desplegando123.com   # OK + "loaded serial ..."
sudo systemctl restart named ; ss -ulpn | grep :53
host tienda.desplegando123.com ; dig +short ...   # preguntar
```
```
zone "desplegando123.com" { type master; file "/etc/bind/db.desplegando123.com"; allow-transfer { any; }; };
zone "31.172.in-addr.arpa" { type master; file "/etc/bind/db.31.172"; };
```
- **La zona se llama como el DOMINIO, no `ns.dominio`** (el fallo número uno; confirmado por el profesor el 27/10). El `ns` es un **registro dentro** de la zona.
- **La zona inversa** lleva la **red** al revés en el **nombre de la zona** (`172.31.0.0/16` → `31.172.in-addr.arpa`; tantos octetos como octetos de red) y el **host al revés en el registro** (IP `172.31.4.77` → `77.4 IN PTR ns.dominio.`).
- **Todos los nombres completos acaban en punto**; sin él, BIND le añade el nombre de la zona detrás. `;` abre un comentario de línea. El MX apunta a un nombre que **tiene su A** (`correo IN A`).
- Sobre el Security Group: **abrir el 53 en UDP y en TCP**. Si cambias algo, **sube el serial**. `allow-transfer { any; }` es solo para el laboratorio.
- Comandos de consulta: `host`, `host -t mx/ns`, `dig` (más información), `dig +short`, `dig +trace`, `nslookup` (Windows/Mac/Linux). **Aviso (simulacro):** `host`/`dig +short` pueden devolver un **CNAME antes de la IP final** si el dominio tiene alias; en el simulacro no había alias.

## 5. Tema 4 · Servidor web Apache
### 5.1 Conceptos
- **Cliente** = navegador; **servidor** = el software que sirve (Apache 2.4, Nginx, IIS). Un sitio web = una carpeta en árbol; Apache sirve por defecto **`/var/www/html`** (definido en `000-default.conf`). Apache se amplía con **módulos** (PHP, SSL, reescritura de URL…) activados con **`a2enmod`**. Puertos **80** (HTTP) y **443** (HTTPS). Métodos **GET/POST/PUT**; códigos 404, 503, 301. Versiones HTTP: **1.1, 2 y 3** (**"HTTP 1.2" no existe**).
- **Virtual hosts (4.5):** un solo Apache sirve varios sitios; decide por la cabecera **`Host:`** de la petición. Tres técnicas: **por nombre** (la usada, la más común; necesita el DNS), **por puerto** y **por IP**.
- **Acceso (4.6):** autenticación (¿quién eres?) → autorización (¿puedes entrar aquí?) → control de acceso (¿desde dónde?). Tipos: **anónima**, **básica** (usuario y contraseña **sin cifrar**, solo es segura dentro de HTTPS), **digest** (MD5), otras (RADIUS, LDAP). Errata: el subtítulo "Servidor DNS" del 4.3 debe decir "Servidor web".

### 5.2 VirtualHost: lectura y comandos
```apache
<VirtualHost *:80>
    ServerName    tienda.desplegando123.com        # el dominio con el que llega la petición
    ServerAlias   www.desplegando123.com           # (solo el principal) para que www caiga aquí
    DocumentRoot  /var/www/html/tienda.desplegando123.com   # a qué carpeta se manda
</VirtualHost>
```
> [!important] "ServerName y DocumentRoot: no hay más" (profesor)
> Un fichero en `/etc/apache2/sites-available/` y una carpeta (con `index.html`) por sitio. `Options -Indexes` quita el listado "Index of /" cuando no hay un `index`.
```bash
sudo apt install -y apache2     # y abrir el 80 en el Security Group ("9 de cada 10 'no me va' son esta regla")
sudo a2ensite tienda.desplegando123.com.conf ; sudo a2dissite 000-default.conf
sudo apache2ctl configtest             # Syntax OK
sudo systemctl reload apache2          # carga el VirtualHost nuevo sin parar el servicio
curl -I http://tienda.desplegando123.com    # solo cabeceras (pueden filtrar la versión: tema de bastionado)
```
> [!warning] `reload` vs `restart`
> Para un VirtualHost basta `reload`. Si lo que cambia es **un módulo** (PHP), hay que hacer `restart`.

### 5.3 HTTPS con Certbot
- **Orden (guía y clase):** **DNS** → **Apache + puerto 80** → **VirtualHost** → probar por el 80 → **abrir el 443** → **HTTPS**. "Si el DNS no resuelve, ni los VirtualHost ni Certbot funcionan."
```bash
sudo apt install -y certbot python3-certbot-apache      # (o por snap, en clase: el comando de pedir el certificado es el mismo)
sudo certbot --apache -d desplegando123.com -d www.desplegando123.com -d tienda.desplegando123.com
sudo certbot renew --dry-run
```
- Certbot habla con **Let's Encrypt** (CA), valida por el **80**, descarga el certificado, crea un segundo VirtualHost (`:443`) y una **redirección de HTTP a HTTPS** (`RewriteRule`). "Con que me contéis que instaláis Certbot y que redirige a HTTPS es suficiente."
- **El candado no significa que el sitio sea de fiar:** solo que la comunicación va cifrada. Fallo real en clase: el 443 cerrado en el Security Group.

### 5.4 WordPress y Moodle (gestores de contenidos, práctica de la actividad 1)
```bash
sudo apt install -y php libapache2-mod-php php-mysql ; sudo systemctl restart apache2     # sin PHP, Apache sirve el código como texto
sudo apt install -y mariadb-server ; sudo mysql        # CREATE DATABASE wordpress; CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '<clave>'; GRANT ALL PRIVILEGES ON wordpress.* ...; FLUSH PRIVILEGES;
cd /tmp && wget https://wordpress.org/latest.tar.gz && tar xf latest.tar.gz
sudo rm -f /var/www/html/blog.desplegando123.com/index.html            # solo el index.html, nunca la carpeta
sudo cp -r wordpress/* /var/www/html/blog.desplegando123.com/          # copia el CONTENIDO
sudo chown -R www-data:www-data /var/www/html/blog.desplegando123.com  # WordPress corre como www-data y necesita escribir
```
- `wp-config.php` (BD, usuario, contraseña, localhost, prefijo `wp_`): a mano o con el asistente. Al terminar: borrar `info.php`.
- **Moodle** (LMS, en `aula.<dominio>`): mismo orden (DNS → VirtualHost → HTTPS → instalar), más extensiones de PHP; su carpeta `moodledata` **nunca** en la parte pública de Apache. "No me descomprime" casi siempre es haber bajado una página HTML, no el `.tgz` (se comprueba con `file`).
- **Actividad 1** (guía): DNS 15 %, tres VirtualHost 10 %, HTTPS con Certbot 10 %, WordPress 20 % y más criterios; el orden importa.

## 6. Qué puede aparecer como "leer", "explicar" o "dibujar"
| Caso | Qué hay que saber |
|---|---|
| Zona DNS | `aula IN A <IP>`; `www IN CNAME dominio.` (**alias, no una IP**; hay que mirar el tipo de registro antes de responder); `@ IN MX 10 mail...` (si no existe `mail IN A`, "se vuelve loco": falta el A); TXT SPF |
| VirtualHost | Atiende `desplegando123.com` desde su `DocumentRoot`; `Options -Indexes`; Certbot crea el `:443` y la redirección |
| Comandos | `host -t ns dominio` (quién es el servidor de nombres), `named-checkzone` (sintaxis de la zona), `systemctl reload apache2` (recarga sin parar), `curl -I` (solo cabeceras) |
| Dibujo | Un servidor con **Elastic IP** que hace de DNS (BIND9, :53) y web (Apache: principal, `blog`, `aula`); un cliente que **primero pregunta al DNS y luego conecta por 80/443** con la cabecera `Host:`; con **leyenda** (flechas numeradas, puertos) |

## 7. Trampas y fallos del simulacro (24/11)
**Test (confirmado en directo, 15 × 0,2):** 1-a · 2-b · 3-c · 4-d · 5-a · 6-c · 7-b · 8-b · 9-a · 10-b · 11-a · 12-b · 13-a · 14-c · 15-b.
- **2:** **PAT** (NAT con sobrecarga), aunque el profesor dudó al leerla.
- **4:** IPv6 = 128 bits. **9/10:** `host`/`dig +short` (ojo con los CNAME). **11:** `/var/www/html` (definido en `000-default.conf`). **15:** la autenticación básica es en **texto plano**.
- **Cortas:** **A. TCP/UDP** (orientado a conexión vs datagrama; ejemplos HTTP/FTP y DNS/streaming; "te pongo un servicio y lo explicas"). **B. DORA** (los 4 mensajes). **C. VirtualHost** (separa varias webs en un servidor; `DocumentRoot`, `Host:` y `ServerName`).
- **Errores típicos a evitar:** zona llamada `ns.dominio`; olvidar el punto final; MX apuntando a un nombre sin A o a un CNAME; CNAME en `@`; no subir el serial; abrir solo el 53 en UDP; copiar la carpeta `wordpress` en lugar de su contenido; usar `restart` cuando basta `reload` (o al revés con un módulo); decir que HTTPS "garantiza que la web es de fiar".

## 8. Pendiente y sin confirmar
- **No hay solucionario escrito:** la corrección del 24/11 fue de palabra. Tu **nota de la Actividad 1** no consta en ningún PDF.
- **`dig +short` con CNAME de por medio:** sin confirmar cómo puntuaría el profesor en el examen de mayo.
- **`DHCPRELEASE` entre los registros DNS** del temario: no sé cuál querrá el corrector; técnicamente no es un registro DNS.
- **Estructura del examen de mayo:** sin confirmar (ver arriba).
- **Los tres dibujos de la clase del 17/11 vs un único dibujo del PDF:** prepara los tres (servidor web con virtual hosts, DNS con BIND9, HTTPS con Certbot), que se integran en el esquema único.
- **Próximo trimestre:** FTP (`vsftpd`, puertos 20/21), correo (SMTP 25, POP3 110, IMAP 143; SPF/DKIM/DMARC), bastionado de cada servicio, streaming y videoconferencia.
- **Actividad 1:** faltan por confirmar el "index con IA" y el segundo gestor de contenidos, que aparecen en la guía pero no se detallaron en clase.
