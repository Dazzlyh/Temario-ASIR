---
asignatura: Seguridad y Alta Disponibilidad (SAD)
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-3: principios de seguridad, seguridad pasiva y disponibilidad, copias de seguridad), con formato de examen y fallos del simulacro
fuente: las 15 notas de clase de SAD del 16/09 al 25/11 (transcripciones, diapositivas y guías de los laboratorios en AWS, enunciado oficial del simulacro; su corrección fue solo oral, sin solucionario escrito)
---
# SAD · Resumen del primer trimestre

> Profesor: Damián Sualdea Soy · Notas de origen: [presentación 16/09](2026-09-16_clase1-presentacion.md) · [principios 23/09](2026-09-23_clase2-principios-seguridad.md) · [MITRE 30/09](2026-09-30_mitre-defensa-servidor.md) · [CID 01/10](2026-10-01_clase3-cid.md) · [Lab red 05/10](2026-10-05_lab2-security-group.md) · [Actividad 1 07/10](2026-10-07_actividad1-mitre-forense.md) · [incidentes 14/10](2026-10-14_tema1-puntos-vista-forense.md) · [seguridad pasiva 21/10](2026-10-21_tema2-seguridad-pasiva.md) · [RTO/RPO/Tier 28/10](2026-10-28_tema2-disponibilidad-rto-rpo-tiers.md) · [copias 04/11](2026-11-04_tema3-copias-3-2-1-tar-rsync-snapshot.md) · [cron y política 11/11](2026-11-11_tema3-cron-ventana-rotacion-gfs-hanoi-politica.md) · [repaso 18/11](2026-11-18_repaso-simulacro-temas-1-2-3.md) · [corrección 25/11](2026-11-25_simulacro-correccion-en-clase.md)

Este resumen está organizado por tema y por tarea. Si el audio contradice al PDF, gana el PDF; si una diapositiva contradice lo que el profesor dijo después en directo, se anota y gana lo último, que es lo que se dijo al corregir el simulacro.

## 1. Formato del examen y de la evaluación

> [!important] Confirmado el 18/11 y el 25/11
> - **El examen es de comprensión, no de recitar** ("no quiero parrafadas"): test, preguntas cortas y **casos prácticos estilo entrevista de trabajo**. Los casos prácticos son **solo interpretar y dibujar, nunca ejecutar ni crear de cero** ("en seguridad no creáis, solo interpretáis").
> - **Simulacro (no puntuó):** 60 min, en papel, sobre 10. El documento real trae **12 preguntas de test × 0,25 = 3 puntos**, **3 cortas × 1 = 3** y **4 casos prácticos × 1 = 4**. El profesor dijo "15 test" al empezar, pero con el documento delante confirmó 12; fíate del documento.
> - **Examen de mayo:** todo el contenido es evaluable. Test + un par de preguntas de desarrollo + ejercicio concreto si hay código o sistemas. Le preocupa que dure solo una hora, así que entrará poco de cada trimestre. **RTO/RPO son "preguntas típicas mías".**
> - **Corrección:** pregunta por pregunta a todos ("para que sea más justo"). **Entregando todas las tareas, la nota mínima es un 8**; con un buen examen puede llegar al 10. Hay que sacar **mínimo un 5 en el examen**.
> - **Pistas dadas el 16/09** (no reconfirmadas después): habrá una pregunta de **RGPD**, otra de **PCI DSS** y otra de **qué metodología de copia usarías en una pyme o en la nube**; la regla 3-2-1 y su variante ampliada **3-2-1-1-0**.
> - **Entregas** (todas en lunes): Actividad 1 (19/10, informe de un incidente real con **MITRE ATT&CK**, 3 puntos), **Actividad 2 (18/01: plan de seguridad pasiva** — lo físico, las copias y el acceso, con sus RTO/RPO; ojo, no "seguridad lógica") y Actividad 3 (15/03: cifrado, anti-malware, PCI DSS y proxy).

## 2. Tema 1 · Principios de seguridad

### 2.1 Conceptos
- **Seguridad informática** = bastionar sistemas, redes y servicios (la parte técnica). **Seguridad de la información** = qué información es confidencial y cómo se protege, con independencia de la tecnología (**ISO 27001**, SGSI).
- **Elementos a proteger** (no los llama "pilares"): **software, hardware y datos**.
- **Factor humano ("capa 8"):** las personas son la primera línea de defensa y el eslabón más frágil; la solución es la **cultura de ciberseguridad**, no un curso suelto.
- **Sin inventario no hay seguridad:** si no sabes qué tienes, no puedes protegerlo (`lscpu`, `free -h`, `dpkg -l | wc -l`).

### 2.2 Tríada CID
| | Qué garantiza | Ejemplo | Cómo se logra |
|---|---|---|---|
| **Confidencialidad** | Solo lee quien debe | Nóminas en una impresora común (fallo) | Permisos (`chmod 600`), cifrado (`openssl enc -aes-256-cbc -pbkdf2`) |
| **Integridad** | Nadie lo cambia sin que se note | Que no te cambien el importe de una factura | **Hash**: `sha256sum`, `debsums` (paquetes), hash publicado antes de instalar |
| **Disponibilidad** | Accesible cuando se necesita | Ransomware (las tres a la vez) | Redundancia, copias; se mide con **MTTR** |
- **Equilibrio:** más confidencialidad (2FA, contraseñas largas) suele significar **menos disponibilidad**. **No siempre caen los tres:** Renfe 2025 (confidencialidad), SEPE/Colonial 2021 (disponibilidad), SolarWinds 2020 (integridad), ransomware (los tres). Saber cuál ha caído decide cómo respondes.
- El hash **comprueba** integridad; **no cifra**.

### 2.3 Activo, amenaza, vulnerabilidad, riesgo, impacto
| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Activo** | Lo que tiene valor | Nóminas, el servidor |
| **Amenaza** | Lo que **puede** dañarlo | Atacante, malware, incendio, error humano |
| **Vulnerabilidad** | Debilidad que hace viable la amenaza | Contraseña débil, software sin parchear, puerto abierto innecesario |
| **Impacto** | Daño al activo cuando ocurre | |
| **Riesgo** | **Probabilidad × impacto** | Se reduce con medidas, nunca llega a cero |

**El riesgo cero no existe** ("quien diga lo contrario vende humo"). Tres estrategias: **reducirlo** (medidas), **transferirlo** (seguro) o **aceptarlo**. Regla práctica: si no usas un servicio, no lo instales y cierra el puerto. Herramientas de análisis de riesgos mencionadas: **MAGERIT** y **PILAR** (cultura general; "no lo he preguntado nunca"). **CVE:** identificador `CVE-año-número` de una vulnerabilidad conocida.

### 2.4 Medidas de protección y seguridad activa/pasiva
| Tipo | Ejemplos | ¿Visto? |
|---|---|---|
| **Prevención** (activa) | Contraseñas largas, firewall/security group, ACL, formación, 2FA | Sí (laboratorios) |
| **Detección** | Logs, SIEM (Wazuh), IDS (Suricata, Snort), antivirus | No implantado aún |
| **Corrección** (pasiva) | Restaurar copias, parchear, aislar la máquina | Solo restaurar copias |

> [!important] Pregunta clave para distinguirlas
> **"¿Esto lo puedo parar?"** Si sí → **activa** (evita el golpe). Si el problema ya ha ocurrido → **pasiva** (reduce el daño). En el simulacro, "evitar que ocurra" era la **activa**; la pasiva es **reducir o reparar el daño cuando el incidente ya ha pasado**. "La activa evita el golpe; la pasiva decide si vuelves en una hora o no vuelves." Ejemplos pasivos: SAI, copias, RAID, extinción de incendios, seguros. La **seguridad lógica** (ACL, TLS, PKI) aún no se ha trabajado.

### 2.5 Incidentes
- **Tres puntos de vista:** organización (coste, impacto legal), usuario (seguir trabajando) y atacante ("por dinero o por datos").
- **Qué hacer tú primero:** **aislar, no apagar** (desconectar de la red para no perder la RAM), **no destruir pruebas** (no restaurar, no limpiar, no borrar logs), **avisar y apuntar la hora exacta**.
- **A quién avisar:** a la organización, **ya**; a la **AEPD en menos de 72 h** si hay datos personales (RGPD art. 33; "32 h" fue un lapsus del audio); INCIBE-CERT o CCN-CERT según el caso.
- **Forense, 4 fases:** **identificar → adquirir → analizar → documentar**. Se trabaja sobre copias, de lo más volátil a lo menos (RAM antes que disco). El informe **nunca nombra a la persona**, solo el equipo.
```bash
sudo cp /var/log/auth.log evidencia_auth.log ; sha256sum evidencia_auth.log     # en el servidor
scp -i labsuser.pem ubuntu@<IP>:~/evidencia_auth.log . ; sha256sum evidencia_auth.log   # mismo hash = no se modificó
```
- **Plan en capas:** antes (prevenir), durante (detectar), después (responder y recuperar). **MTTR:** Colonial ~6 días; SEPE, semanas. "La diferencia entre un susto y una catástrofe es cuánto tardas en volver."
- **MITRE ATT&CK:** framework público de **tácticas** (objetivo del atacante) y **técnicas** (cómo lo consigue), con grupos y mitigaciones. Ejemplos: **T1110 fuerza bruta** (*Credential Access*), **T1566 phishing** (*Initial Access*). Los ataques reales se ven en el propio servidor: `tail -f /var/log/auth.log`, `grep "Invalid user" /var/log/auth.log`. **fail2ban** banea una IP tras varios fallos.

## 3. Tema 2 · Seguridad pasiva: física, ambiental y disponibilidad

### 3.1 Seguridad física y ambiental (2.2 y 2.3 "enteros", PDF)
| Pieza | Qué se dijo |
|---|---|
| **CPD** | Donde van los servidores; si hay un problema físico, el objetivo es que **los datos permanezcan** |
| **Acceso y ubicación** | Control de acceso (tarjeta, registro); fuera de zonas inundables |
| **Suelo técnico** | Elevado ~50 cm con el cableado por debajo |
| **Clima** | Control de temperatura y humedad (depende de la zona: costa = humedad) |
| **SAI (UPS)** | Batería para que no haya apagón brusco y arranque el **grupo electrógeno**. **Dimensionar NO entra** |
| **Incendios** | Detección y extinción; **plan ante catástrofes (DRP)** |

Ejemplo del casco: **el presupuesto de seguridad debe ser proporcional al riesgo real** (probabilidad × impacto). El profesor usa una matriz de riesgo tipo semáforo.

### 3.2 Disponibilidad
```
Disponibilidad = MTBF / (MTBF + MTTR)      → solo hay dos palancas: que falle menos (MTBF) y que se arregle antes (MTTR)
```
| Disponibilidad | Nombre | Parada al año |
|---|---|---|
| 99 % | dos nueves | ≈ 3,65 días |
| 99,9 % | tres nueves | ≈ 8,8 h |
| 99,99 % | cuatro nueves | ≈ 52 min (4 min al mes) |
| 99,999 % | cinco nueves | ≈ 5 min |

El **100 % no existe**. **Disponibilidad ≠ fiabilidad:** lo que nota el usuario es la disponibilidad. **SLA** = contrato que promete un nivel y compensa si no se cumple (AWS: 99,99 % mensual).

### 3.3 RTO y RPO
| | Qué mide | Se baja con |
|---|---|---|
| **RTO** | **Cuánto tardo** en volver a funcionar | Repuestos, sitio alternativo, un plan |
| **RPO** | **Cuántos datos puedo perder** (antigüedad de la última copia útil) | **Más copias, más a menudo** |

RPO de 24 h = copia diaria; RPO de 1 h = copia cada hora. **Las fija la organización** (consultoría/riesgos), no el técnico. **Mandan en la política de copias del Tema 3 y en la Actividad 2.** Trampa del simulacro: con la palabra "tarda", sería RTO, no RPO.

### 3.4 Redundancia, Tier y DRP
| Esquema | Qué es |
|---|---|
| **N** | Justo lo necesario, sin repuesto |
| **N+1** | Un repuesto |
| **2N** | Duplicado completo, dos salas con acometidas distintas |

| Tier | Redundancia | Disponibilidad | Parada anual |
|---|---|---|---|
| I | N | 99,671 % | ≈ 28,8 h |
| II | N+1 parcial | 99,741 % | ≈ 22 h |
| III | N+1, mantenible en caliente | 99,982 % | ≈ 1,6 h |
| IV | 2N, tolerante a fallos | 99,995 % | ≈ 26 min |

El salto grande es del II al III (norma TIA-942). Un CPD de pyme/FP suele ser Tier I-II; banco u hospital, III-IV. **DRP:** documento paso a paso (quién, en qué orden, con qué recursos); "no se improvisa nada"; se aprueba y se ensaya con simulacros. **Auditoría de copias:** "¿has restaurado alguna este mes?". Casos: **AWS 20/10/2025** (caída de us-east-1 por un fallo de DNS en DynamoDB: no concentres todo en una región) y **OVH 2021** (incendio en Estrasburgo que empezó en un SAI).
**Alta disponibilidad (adelanto, Tema 9):** RAID (N+1), clúster con balanceo (2N), **IP flotante/Elastic IP**, *failover*.

## 4. Tema 3 · Copias de seguridad

### 4.1 Qué copiar y cómo
- **No se copia todo el servidor:** se copia lo **irreemplazable o configurado por ti** (`/etc`, bases de datos, `/var/www/html`, logs). Lo que se reinstala con `apt` no.
- **Regla 3-2-1:** **3 copias** (el original + 2), **2 soportes** distintos, **1 fuera del sitio**. "Una copia que no has restaurado no es una copia, es una esperanza."
- **En frío** (paras el servicio: fiable, pero sin servicio) o **en caliente** (sin parar, pero una **base de datos** puede quedar corrupta a mitad de una transacción): se usa **`mysqldump`** o se para el servicio. Por eso se separa la BD del cómputo (RDS).
- **RAID no es copia** (postura del profesor).

### 4.2 Tipos (el criterio de restauración es lo que se pregunta)
| Tipo | Guarda | Para restaurar necesitas |
|---|---|---|
| **Completa** | Todo | Solo ella (**la más rápida**) |
| **Incremental** | Lo cambiado desde la **última copia de cualquier tipo** | Completa + **todas** las incrementales |
| **Diferencial** | Lo cambiado desde la **última completa** (va creciendo) | Completa + **la última** diferencial |

Entre incremental y diferencial, **la diferencial restaura más rápido**; la incremental es la que se hace más rápido y pesa menos. Truco: "la diferencial se carga sobre la completa; la incremental, sobre las anteriores". Si se corrompe la completa, todo lo que dependa de ella se pierde. Temario: <4 GB, copia total; >50 GB con pocos cambios, total + diferenciales; >50 GB con muchos cambios, total + incrementales.

### 4.3 `tar`, `rsync` y `cron`
```bash
tar -czf copia_$(date +%F).tar.gz -C /home datos   # empaqueta (c) y comprime con gzip (z), con fecha; -C cambia de carpeta antes
tar -xzf completa.tar.gz -C /home                  # restaura (x = extraer)
rsync -a --delete /home/datos/ /copias/espejo/     # sincroniza; --delete deja un ESPEJO exacto (también borra lo borrado)
crontab -e   |   crontab -l                        # editar / listar la tabla de tareas del usuario
grep CRON /var/log/syslog | tail                   # comprobar que cron la ejecutó
```
> [!important] Lo que repitió el profesor
> - **`tar` NO es compresión: empaqueta** (la compresión es `gz`). **`rsync` sincroniza**, no es un tipo de copia por sí mismo.
> - **`cron` es el demonio; `crontab` es el comando.** 5 campos: **minuto · hora · día del mes · mes · día de la semana** (**domingo = 0**, lunes = 1 … sábado = 6; `1-5` = lunes a viernes; `*/2` = cada 2). No hay año. En `crontab`, **`%` se escribe `\%`**, o la tarea falla en silencio. Siempre rutas absolutas.
> - **"Pondré líneas de `crontab` para interpretar"** (examen y simulacro).

Política de ejemplo (`sad1`):
```
0 3 * * 0   tar -czf /home/ubuntu/copias/completa-$(date +\%F).tar.gz -C /home/ubuntu datos   # domingo 3:00: completa
0 2 * * 1-6 rsync -a /home/ubuntu/datos/ /home/ubuntu/copias/espejo/                            # lunes a sábado 2:00: espejo
```
La completa va el domingo porque **hay más ventana**; el espejo diario es más rápido y cabe de madrugada. Matiz: un `rsync -a` sin `--delete` no propaga borrados y no guarda historial; la completa es la única copia fechada.

### 4.4 Ventana, retención y rotación
- **Ventana de copia:** franja en la que se puede copiar sin molestar (madrugada). **La copia tiene que caber en la ventana**: si la total tarda 6 h y la ventana es de 4 h, no cabe → **incrementales**. Cuidado con las actualizaciones (Windows: segundo martes del mes).
- **Orden de decisión:** primero se fija el **RPO** (cada cuánto), y a partir de él se trabaja la ventana.
- **Rotación y retención** (no se puede guardar todo: "Diógenes digital"): **GFS (abuelo-padre-hijo)** = diaria, semanal, mensual (intuitiva); **torres de Hanói** = más eficiente pero más difícil de llevar a mano (el detalle de Hanói **se puede dejar**, PDF). Política de la guía: datos diaria incremental 1 semana; sistema completa semanal 1 mes (**snapshot AWS**); hito mensual 1 año.
- **Snapshot de AWS:** copia exacta del **volumen entero**, guardada aparte del servidor; complementa a `tar`/`rsync` (que copian ficheros). Ficheros a diario, snapshot del sistema de vez en cuando. **S3:** almacenamiento de objetos barato (Standard, Glacier); por defecto **privado**.
- **Restaurar en un servidor aparte para medir el RTO real.** "La mejor copia es la que se hace sola."
- **RPO según el negocio:** supermercado/banca (mínimo), gestoría (1-2 al día, más en periodos fiscales), academia (semanal; diario si es online).

## 5. Laboratorios en AWS (`sad1`): diagnóstico de red
```bash
ping -c4 <IP> ; nmap -Pn -F <IP> ; ss -tlnp       # ¿se llega? ¿qué escucha la máquina?
nmap -p 8080 <IP>                                 # filtered / closed / open
curl -I http://localhost ; sudo systemctl stop apache2 ; uptime   # tirar el servicio y medir el MTTR
```
| nmap | Significa |
|---|---|
| **filtered** | Problema de **regla** (el cortafuegos ni contesta) |
| **closed** | Problema de **servicio** (llega, pero no hay nadie dentro) |
| **open** | Regla abierta + servicio escuchando |

- **"No responde al ping" NO es "está caído"** (ICMP no usa puerto). Se diagnostica en orden: **primero si se llega, luego si responde**. **TCP** (conexión, fiable; HTTP 80) vs **UDP** (sin conexión; DNS 53): la regla del security group distingue el protocolo. **Telnet (23)** manda usuario y contraseña en claro; **SSH (22)** cifra.
- En el laboratorio: **Stop, nunca Terminate**; la IP pública cambia en cada arranque; quitar las reglas de prueba al terminar.

## 6. Qué puede aparecer como "interpretar" o "dibujar"
| Caso | Qué hay que saber |
|---|---|
| Línea de `crontab` | Cuándo se ejecuta cada campo y qué hace cada opción (`-czf`, `-C`, `--delete`, `1-6`, `\%F`) |
| Hash de origen y de la restauración | Si coinciden, la restauración es **íntegra**; el log de cron prueba que la copia **sí se ejecutó a su hora** |
| `tar` / `rsync` / `crontab -l` | `tar -czf` empaqueta y comprime; `tar -xzf` restaura; `rsync -a --delete` espeja; `crontab -l` lista |
| **Dibujo de la 3-2-1 en un servidor** | Original + 2 copias, 2 soportes, 1 fuera de la oficina, y **qué comando saca cada flecha** (`tar` para la completa, `rsync` para el espejo). **Entra** (PDF) |

## 7. Trampas y fallos del simulacro (25/11)
| # | Respuesta | Matiz |
|---|---|---|
| 1 | Disponibilidad | — |
| 2 | Integridad | "Hemos cambiado el contenido" |
| 3 | Correctora | Actúa después, para reparar (restaurar) |
| 4 | Reducir o reparar el daño cuando ya ha pasado | "Evitar que ocurra" es la **activa** |
| 5 | Cuanto más daño causaría perderlo o que fallara | Definición de criticidad del activo |
| 6 | Cifrado asimétrico | La única de tipo **lógico**; las demás son físicas/ambientales |
| 7 | **Sin cerrar** | El profesor dudó entre "evitar el sobrecalentamiento" y "cumplir la normativa" (control de temperatura y humedad). Repasa ambas y pregúntalo en el foro |
| 8 | El sitio y los equipos | La seguridad física y ambiental protege el soporte físico |
| 9 | Lo cambiado desde la última copia (sea del tipo que sea) | Incremental |
| 10 | Lo cambiado desde la última **completa** | Diferencial |
| 11 | Cuántos datos puedes permitirte perder y, por tanto, cada cuánto copiar | **RPO** (con "tarda" sería RTO) |
| 12 | A las 2:00, de lunes a viernes | `1-5` |

Cortas del simulacro: CID con ejemplo (HTTPS, hash de una descarga, página web accesible); RPO y ventana de copia (primero el RPO); qué copia **restaura más rápido** (completa; entre incremental y diferencial, la **diferencial**).

## 8. Pendiente y sin confirmar
- **3-2-1, ¿el original cuenta?** La diapositiva 14 de la Clase 10 dice que no; el profesor, en clase y al corregir, "la original y 2 secundarias". **Para el examen, original + 2 copias**, salvo que el foro diga otra cosa.
- **Pregunta 7 del test** sin cerrar (ver arriba).
- **MTTR/MTTD:** el profesor pidió revisar si entran; sin confirmar. Una pregunta de test sobre MTTR tenía un error y "se dará por buena cualquier respuesta" (sin confirmar de qué test).
- **Simulacro por trimestre de 90 min:** propuesta suya, pendiente de su coordinadora.
- **Aviso:** habrá que saber dibujar criptografía asimétrica en el 2.º trimestre (Ciber o SAD).
- **No recibidos:** la transcripción del 2/11 (fase 1 del servidor), el documento de la práctica de copias del 4/11 y la presentación del 11/11 (las líneas de `crontab` se reconstruyeron).
- **Fechas de entrega** de las Actividades 2 y 3: confirmar en el campus.
