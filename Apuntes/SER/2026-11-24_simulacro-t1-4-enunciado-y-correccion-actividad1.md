---
asignatura: Servicios en Red e Internet (SER)
fecha: 2026-11-24
tema: "Simulacro de los Temas 1 a 4 (enunciado, guía de estudio y repaso del profesor) y corrección comentada de la Actividad 1"
fuente: PDFs del profesor recibidos el 25/11 (SER_Simulacro_T1-4.pdf, 5 págs. enunciado en blanco; SER_Simulacro_Guia_estudio.pdf; SER_Repaso_T1-4.pdf; SER_Repaso_T1-4_Presentacion.pdf; SER_Actividad1_Correccion.pdf) **+ actualización: transcripción de la clase de corrección en directo del propio 24/11** (42 min). **Tampoco en esta clase hay solucionario escrito**: el profesor corrige leyendo el enunciado y dando la respuesta de palabra. Mis respuestas de más abajo ya no son una suposición: están contrastadas y corregidas contra lo que dijo en clase.
---
# SER · Simulacro T1-4 (martes 24/11) y corrección de la Actividad 1

> Anterior: [Repaso del 17/11: dibujos, zonas y comandos](2026-11-17_repaso-simulacro-dibujos-dns-apache-https.md) · Profesor: Damián Sualdea Soy

Convención: **(PDF)** = documento del profesor, **(mío)** = añadido o deducido por mí, **(web)** = conocimiento general no contrastado en esta sesión.

> [!important] Lo imprescindible
> - **Formato (PDF):** 60 min, sin ordenador, sobre papel, **no cuenta nota**. Test 15 × 0,2 = **3 puntos**; 3 cortas × 1 = **3**; 4 casos prácticos × 1 = **4**. Reparto sugerido: ~15 min test, 15 cortas, 20 casos. **El test no penaliza: contesta siempre.** Es «el mismo formato del examen de mayo».
> - **Casos (PDF):** leer una **zona DNS**, leer un **VirtualHost**, explicar **4 comandos** y **dibujar** un servidor con Elastic IP que es DNS y web a la vez, con tres sitios, un cliente por nombre y **leyenda**.
> - **Dónde estudiar (PDF):** T1 → Clases 2 y 3 + Lab 1; T2 → Clase 4 + Lab 2; T3 → Clases 5 y 6 + Lab 3; T4 → Clases 7 y 8, Lab 4 y Clase 9. «Si sabes montar y leer [DNS → Apache → VirtualHost → HTTPS], el simulacro te sale.»
> - **Actividad 1:** la corrección dice que el fallo más repetido fue **dejar la URL en `http` tras activar HTTPS**.

## Qué dicen los PDFs de repaso (resumen contra mi nota del 17/11)

| Tema | Entra (PDF) | Diferencia con el audio del 17/11 |
|---|---|---|
| 1 | Rangos de puertos; NAT estático/dinámico/**PAT**; TCP (fiable, saludo SYN, SYN-ACK, ACK) frente a UDP; OSI 7 capas y TCP/IP 4; IPv4 32 bits, IPv6 128 | El audio no citaba el saludo de 3 pasos ni IPv4/IPv6: **sí entran** |
| 2 | DORA; ámbito, exclusión, reserva (IP fija por MAC) y concesión (*lease*); Ubuntu 24.04 usa `systemd-networkd`/netplan, no `dhclient` | El audio decía «solo el DORA»: los conceptos **también** |
| 3 | Registros A, AAAA, CNAME, MX, NS, TXT, PTR; leer una zona; directa frente a inversa | Coincide |
| 4 | `/var/www/html`, módulos (`a2enmod`), VirtualHost por nombre y cabecera `Host:`, `a2ensite` + reload, 80/443, GET, **autenticación básica = texto plano**, Certbot | La autenticación básica **sí** sale (pregunta 15), aunque `htpasswd` «no entre» como práctica |

**Comandos (PDF):** `host`, `host -t mx`, `host -t ns`, `dig +short`, `named-checkzone`, `a2ensite`, `systemctl reload apache2`, `curl -I`, `certbot --apache -d`.

> [!warning] Erratas del temario que «avisó» el profesor (PDF)
> `DHCPRELEASE` **no** es un registro DNS (es un mensaje de DHCP); **«HTTP 1.2» no existe** (las versiones son 1.1, 2 y 3); el subtítulo «Servidor DNS» del 4.3 debe decir «Servidor web». «Para el examen vale lo del temario, pero conviene saberlo.» **(Mío)** Si una pregunta de test te pone `DHCPRELEASE` entre los registros, no sé cuál querrá el corrector: yo marcaría lo correcto técnicamente y lo anotaría; **sin confirmar**.

---

# Corrección comentada de la Actividad 1 (PDF, 1 página)

Entregada el 16/11. Pesos (sobre 10): DNS 15 %, tres VirtualHost 10 %, HTTPS 10 %, WordPress 20 %, segundo CMS 20 %, `index.html` con IA 10 %, documentación 15 %. **Es el mismo reparto que ya constaba en las diapositivas del 3/11.** No trae notas ni la tuya.

| Criterio | Fallos que más restaron (PDF) | Cómo evitarlo |
|---|---|---|
| **DNS (15 %)** | Usar el archivo `hosts` en vez de un dominio real; **no subir el serial** al cambiar la zona; **faltar el TXT** | `host`/`dig` resolviendo a tu IP; serial +1 |
| **3 VirtualHost (10 %)** | Los tres sitios dan la misma página: falta `a2ensite` + reload, o `ServerName` repetido. **Desactivar `000-default.conf`** | `a2dissite 000-default.conf`, `configtest` |
| **HTTPS (10 %)** | **443 cerrado** en el grupo de seguridad; lanzar Certbot **antes de que propague** el dominio | Certbot valida por el 80 y sirve por el 443: ambos abiertos |
| **WordPress y 2.º CMS (20 % c/u)** | **URL en `http` tras activar HTTPS**: WordPress *Ajustes → Generales*; Moodle `$CFG->wwwroot` en `config.php`. **`moodledata` dentro del árbol web** (debe ir fuera). Extensiones de PHP sin instalar | Ver [Lab 4](2026-11-04_laboratorio4-wordpress-php-mariadb.md) |
| **`index.html` con IA (10 %)** | Tenía que estar hecho con IA **e indicarlo** (decir que se generó con IA y, mejor, **qué se pidió**) | Pon el *prompt* en la documentación |
| **Documentación (15 %)** | Sin capturas ni explicar decisiones, la nota baja | «El qué y el porqué» |

> [!important] Lo que te llevas (PDF)
> El orden salva la actividad: **DNS → Apache → VirtualHost → probar por el 80 → HTTPS**. Y al activar HTTPS, **cambia la URL del sitio a https**.

> [!warning] Contradicción con la clase del 10/11
> En clase el profesor creó `moodledata` en `/var/www/html/moodledata` (dentro de la carpeta pública), pero esta corrección lo cuenta como fallo. **Manda el PDF**, como ya recogen la guía del Lab 4 y su nota: `/var/moodledata`, `0770`.

---

# Simulacro del 24/11: enunciado (para practicar)

> Primero el enunciado completo; **mis respuestas están al final**. Hazlo a mano en 60 min sin mirar.

## Bloque 1 · Test (15 × 0,2)

1. Rango de puertos «bien conocidos»: a) 0–1023 · b) 1024–49151 · c) 49152–65535 · d) 1–65535.
2. Muchos equipos de una red privada salen con UNA IP pública, distinguidos por el puerto: a) NAT estático · b) PAT (NAT con sobrecarga) · c) NAT uno a uno · d) un proxy.
3. El modelo OSI tiene: a) 4 capas · b) 5 · c) 7 · d) 3.
4. Una dirección IPv6 mide: a) 32 bits · b) 48 · c) 64 · d) 128.
5. El tiempo que el servidor DHCP cede una dirección: a) concesión (lease) · b) exclusión · c) difusión · d) reserva.
6. Dirección fija que el DHCP entrega siempre al mismo equipo según su MAC: a) exclusión · b) ámbito · c) reserva · d) concesión.
7. Registro DNS nombre → IPv6: a) A · b) AAAA · c) PTR · d) CNAME.
8. Registro DNS IP → nombre (inversa): a) A · b) PTR · c) CNAME · d) MX.
9. Comando que pregunta por el MX: a) `host -t mx dominio` · b) `ping dominio` · c) `ss -t dominio` · d) `ip route dominio`.
10. `dig +short desplegando123.com` muestra: a) la ruta de red · b) solo la IP a la que resuelve · c) los puertos abiertos · d) el estado del servicio DNS.
11. Carpeta que sirve Apache por defecto en Ubuntu: a) `/var/www/html` · b) `/etc/apache2` · c) `/home/www` · d) `/srv/web`.
12. Comando que activa un VirtualHost: a) `named-checkzone` · b) `a2ensite` · c) `systemctl dns` · d) `htpasswd`.
13. Método HTTP que pide un recurso para mostrarlo: a) GET · b) POST · c) DELETE · d) PUT.
14. Un servidor web sirve HTTP en el puerto: a) 22 · b) 53 · c) 80 · d) 67.
15. La autenticación básica de Apache envía usuario y contraseña: a) cifrados con MD5 · b) en texto plano (base64) · c) dentro de un certificado · d) no los envía nunca.

## Bloque 2 · Cortas (3 × 1; 3-4 líneas cada una)

- **A.** Diferencia entre TCP y UDP y un servicio de cada uno.
- **B.** Proceso DORA: qué hace cada uno de los cuatro mensajes.
- **C.** Qué es un VirtualHost de Apache y por qué permite varias webs con una sola IP.

## Bloque 3 · Casos prácticos (4 × 1)

**D. Zona DNS** (`/etc/bind/db.desplegando123.com`):

```
$TTL 86400
@     IN SOA dns1.desplegando123.com. admin.desplegando123.com. (
          2026112402 ; serial
          3600 ; refresh
          1800 ; retry
          1209600 ; expire
          86400 ) ; minimum
@     IN NS    dns1.desplegando123.com.
@     IN NS    dns2.desplegando123.com.
@     IN MX 10 mail.desplegando123.com.
@     IN A     184.197.19.142
@     IN TXT   "v=spf1 mx -all"
dns1  IN A     184.197.19.142
dns2  IN A     184.197.19.150
mail  IN A     184.197.19.142
www   IN CNAME desplegando123.com.
blog  IN A     184.197.19.142
aula  IN A     184.197.19.142
```
1. ¿A qué IP resuelve `aula.desplegando123.com`? ¿Y `www.desplegando123.com` (fíjate en su tipo de registro)?
2. ¿Qué hacen la línea MX y la TXT con `"v=spf1 mx -all"`?

**E. VirtualHost** (`/etc/apache2/sites-available/desplegando123.com.conf`):

```apache
<VirtualHost *:80>
    ServerName desplegando123.com
    ServerAlias www.desplegando123.com
    ServerAdmin admin@desplegando123.com
    DocumentRoot /var/www/html/desplegando123.com
    <Directory /var/www/html/desplegando123.com>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/desplegando123_error.log
    CustomLog ${APACHE_LOG_DIR}/desplegando123_access.log combined
</VirtualHost>
```
1. ¿Qué nombres atiende y desde qué carpeta?
2. ¿Qué hacen `Options -Indexes` y `AllowOverride All`?
3. Está en el 80: ¿qué pasos darías para servirlo también por HTTPS?

**F. Comandos:** explica cada uno: (1) `host -t ns desplegando123.com` · (2) `named-checkzone desplegando123.com /etc/bind/db.desplegando123.com` · (3) `sudo systemctl reload apache2` · (4) `curl -I http://desplegando123.com`.

**G. Dibujo:** un único servidor con Elastic IP que es DNS (BIND9) y web (Apache), tres sitios (principal, `blog`, `aula`) y un cliente que accede por nombre (primero al DNS, luego HTTP/HTTPS). **Con leyenda.**

---

# Corrección dada en clase el 24/11 (de palabra, sin solucionario escrito)

## Test — confirmado en directo

1-a · 2-b · 3-c · 4-d · 5-a · 6-c · 7-b · 8-b · 9-a · 10-b · 11-a · 12-b · 13-a · 14-c · 15-b.

**Coincide al 100 % con mi reconstrucción anterior.** Matices que añadió el profesor al leerlas:
- **2 (PAT):** la lee con dudas en voz alta ("no me la sé bien"), pero el enunciado que tiene delante confirma **b) PAT (NAT con sobrecarga)**.
- **4 (IPv6, 128 bits):** su truco mental es **"doblar siempre"**: IPv4 son 32 bits → el doble, 64 → el doble otra vez, **128**.
- **9/10 (comandos `host`/`dig`):** un compañero (Manuel) avisa en clase de que `host -t mx dominio` o `dig +short` pueden devolver, según el dominio, **un CNAME antes de la IP final**, no solo la IP directa. Para este dominio concreto (`desplegando123.com`) no hay CNAME de por medio y la respuesta del enunciado (**a** y **b**) es correcta, pero **ojo en el examen real**: si el dominio tiene un alias CNAME, `dig +short` puede mostrar varias líneas (el CNAME y luego la IP), no solo "la IP".
- **11 (carpeta por defecto):** la relaciona con el fichero `/etc/apache2/sites-available/000-default.conf`, que es donde se define esa ruta por defecto (`/var/www/html`).
- Avisa de que **`host`, `dig` y `nslookup`** sirven los tres para esto (`nslookup` también existe en Mac): "quiero que salgáis del… usad distintas herramientas".

## Cortas — confirmado en directo

- **A. TCP/UDP:** confirma TCP = orientado a conexión (modelo cliente-servidor), UDP = datagrama, no orientado a conexión. Dice explícitamente que **no suele preguntar la teoría del saludo de 3 pasos a fondo** en esta pregunta corta, pero sí puede pedir "te pongo un servicio y lo explicas" (ver ejemplos de streaming y DNS). Ejemplos que cita él: TCP → HTTP, FTP; UDP → DNS, streaming.
- **B. DORA:** confirma los 4 mensajes: **Discover** (el cliente pregunta si hay DHCP), **Offer** (el servidor ofrece una IP libre), **Request** (el cliente la pide) y **Ack** (el servidor confirma que esa IP queda asignada). Aclara que puede preguntarlo tanto en cortas como en test ("os pregunté DORA, y esto puede caer en cortas o en test").
- **C. VirtualHost:** confirma que es el fichero que separa las webs dentro de un mismo servidor, permitiendo que varios dominios vayan a carpetas distintas aunque compartan IP; menciona que se puede hablar de `DocumentRoot`, de la cabecera `Host:` de la petición y del `ServerName`.

## D · Zona DNS — confirmado en directo

1. **`aula` → 184.197.19.142** (registro A directo). **`www`** es un **CNAME**: no resuelve él mismo, apunta al dominio principal (`desplegando123.com.`), que a su vez resuelve a la misma IP (**184.197.19.142**) — remarca que hay que fijarse en el tipo de registro antes de responder.
2. **MX:** dice dónde está el servidor de correo del dominio (`mail.desplegando123.com.`). **TXT (`v=spf1 mx -all`):** es el registro **SPF**, una medida de **reputación**: le dice al mundo "estos son los servidores autorizados a enviar correo en mi nombre" para no acabar en spam. El profesor amplía (fuera de lo que pide el enunciado, pero lo deja caer para más adelante): para montar un servidor de correo de verdad hace falta, además del SPF, instalar **OpenDKIM** (firma los mensajes) y **OpenDMARC**; sin los tres, servicios como Gmail rechazan el correo.

## E · VirtualHost — confirmado en directo

1. Atiende **`desplegando123.com`**, desde la carpeta que marca el `DocumentRoot`.
2. **`Options -Indexes`:** confirmado — quita el listado automático de la carpeta cuando no hay un `index` (el "Index of /"). El profesor hace una demo en directo buscando páginas reales con "Index of" expuesto en Internet para que se vea el problema de seguridad que es dejarlo activado por defecto.
3. **HTTPS con Certbot:** confirmado — Certbot se conecta, descarga un certificado para tu VirtualHost y crea automáticamente un segundo VirtualHost (`:443`) con una regla de redirección (`RewriteRule`) de HTTP a HTTPS. "Con que me contéis que instaláis Certbot y que redirige la página a HTTPS automáticamente, es suficiente" — no hace falta saber el detalle interno del rewrite.

## F · Comandos — confirmado en directo

1. `host -t ns desplegando123.com` → pregunta **quién es el propietario (servidor de nombres) de la zona** de ese dominio.
2. `named-checkzone` → **comprueba la sintaxis del fichero de zona** antes de aplicarlo.
3. `systemctl reload apache2` → **recarga la configuración sin parar el servicio** (sirve para activar un VirtualHost nuevo). **Matiz importante:** esto **no vale igual si lo que cambia es un módulo** de Apache — un módulo nuevo exige `restart`, no `reload`; para VirtualHosts, `reload` es suficiente.
4. `curl -I` → pide **solo las cabeceras HTTP**, sin descargar la página (como un `telnet` simplificado). Un compañero añade un aviso de seguridad real: esas cabeceras pueden filtrar la versión de Ubuntu, de Apache o de Nginx, y eso es justo lo que penalizan las auditorías de seguridad — motivo para ocultarlas cuando se vea bastionado.

## G · Dibujo — confirmado en directo

Mismo esquema de siempre: **un único servidor con Elastic IP**, haciendo de DNS (BIND9) y web (Apache) a la vez, sirviendo tres sitios (principal, `blog`, `aula`) y un cliente que primero pregunta al DNS y luego conecta por HTTP/HTTPS, con leyenda. El profesor no añade matices nuevos más allá de insistir en que se corrige **por elementos y conexiones, no por el dibujo en sí** (ya lo decía el 17/11).

```
Cliente ──(1) ¿blog.desplegando123.com? (UDP 53)──▶ Servidor con Elastic IP <IP>
        ◀─(2) A: <IP> ───────────────────────────  ├─ BIND9 (DNS, :53): zona desplegando123.com
Cliente ──(3) HTTP :80 / HTTPS :443, Host: blog… ─▶ └─ Apache (web)
                                                         ├─ desplegando123.com      → /var/www/html/desplegando123.com
                                                         ├─ blog.desplegando123.com → /var/www/html/blog.desplegando123.com
                                                         └─ aula.desplegando123.com → /var/www/html/aula.desplegando123.com
LEYENDA: flechas numeradas = orden de la consulta; :53 DNS, :80 HTTP, :443 HTTPS; <IP> = Elastic IP
```

---

## Sin confirmar / sin recibir

- **Clave oficial escrita:** sigue sin existir; esta corrección es de palabra, no hay PDF solucionario para SER.
- **`dig +short` con CNAME de por medio:** sin confirmar cómo puntuaría el profesor si el examen de mayo usa un dominio con alias (ver aviso en el test, preguntas 9/10).
- **Tu nota de la Actividad 1:** no consta en ningún PDF.
- **Si el examen de mayo es igual** que el simulacro: lo dice el profesor; no lo he visto.
- **Examen de mayo y `DHCPRELEASE`:** ver aviso arriba.
- Próximo contenido anunciado (de pasada, logística): tras cerrar DNS/web, vienen **FTP**, **servidor de correo** (con el añadido de SPF/DKIM/DMARC) y **bastionado** de cada servicio; más adelante, **streaming** y una práctica de videoconferencia.
