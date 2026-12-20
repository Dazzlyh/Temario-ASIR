---
asignatura: Digitalización
fecha: 2026-12-20
tema: Resumen del primer trimestre (Temas 1-3: digitalizar, IT/OT, Industria 4.0/5.0, tecnologías habilitadoras y cloud), con formato de examen y respuestas del simulacro
fuente: las 6 notas de clase de Digitalización del 17/09 al 26/11 y el temario oficial citado en ellas; resumen pensado para estudiarse sin ver las grabaciones
---
# Digitalización · Resumen del primer trimestre

> Profesor: David Cantos · Notas de origen: [presentación 17/09](2026-09-17_presentacion-modulo-evaluacion.md) · [Tema 1 01/10](2026-10-01_tema1-que-es-digitalizar-it-ot-convergencia.md) · [Tema 2 15/10](2026-10-15_clase3-digitalizacion.md) · [cierre Tema 2 y Tema 3 29/10](2026-10-29_tema2-cierre-ia-sostenibilidad-tema3-cloud.md) · [repaso y caso ERP 12/11](2026-11-12_repaso-temas1-3-caso-erp-5-tiendas-simulacro.md) · [simulacro 26/11](2026-11-26_simulacro-examen-30-preguntas-temas1-3.md)

Este resumen se puede estudiar solo: lo que las notas marcan como "del temario oficial, no comentado en clase" se incluye aquí porque **el examen sale del temario de la plataforma**, no de lo que se comenta en directo.

## 1. Formato del examen y de la evaluación

> [!important] Confirmado el 12/11 y el 26/11
> - **Examen solo tipo test: 20 preguntas, 4 opciones, una sola correcta; 10 puntos repartidos entre las 20 preguntas; 5 para aprobar.** **No hay penalización** ("no habrá resta"): contesta siempre, aunque dudes. Entran **Temas 1-3 este trimestre**; los **Temas 4 y 5** (2.º trimestre) también caerán en el final.
> - **Solo cae lo que está en el temario oficial** (los PDF de la plataforma). Lo que se comenta aparte en clase es material de apoyo.
> - Las preguntas del simulacro estaban **casi literalmente copiadas del temario**; muchas se resuelven por lógica o por descarte. Consejo del profesor: no memorices definiciones palabra por palabra, haz una **chuleta corta por tecnología** (qué es, dónde se usa, con qué dispositivos se asocia).
> - **Regla de oro de las preguntas de criterio:** "la mejor opción no es la más cara ni la más moderna, sino la que garantiza las necesidades de esa empresa con coste y riesgos asumibles"; se decide con un análisis completo, no solo por el precio.
> - **Calendario y tests:** módulo transversal, sin actividades; evaluación continua = **un test por tema (5)**, 3 puntos cada uno, con tope de 10 ("con 3 tests ya tendrías un 9"). El examen presencial se ordena del **13 al 23 de mayo** (según el calendario que mostró) y hay que sacar **≥ 5** para que haga media con la continua. La fecha tope de los tests está en el aula. El examen de Digitalización y el de Sostenibilidad comparten **una hora de examen** (ver nota de Sostenibilidad).

## 2. Tema 1 · Qué es digitalizar, IT vs OT e Industria 4.0/5.0
### 2.1 Digitalizar
> [!important] Las ideas que el profesor pidió que se quedaran
> 1. **Tener tecnología no es estar digitalizado.** Se puede tener ERP, sensores y máquinas modernas y seguir con "información desconectada".
> 2. **Digitalizar = integrar** los datos de **IT y OT** (convergencia) para una **visión global** y actuar de forma coordinada.
> 3. *"Una empresa no está digitalizada por tener mucha tecnología, sino por utilizar datos y sistemas conectados para mejorar sus procesos y tomar mejores decisiones."* Resumen: **datos que fluyen, decisiones que mejoran**.
> 4. Pasar de papel a Excel o tablet es **un primer paso básico**, no una digitalización completa (el simulacro lo preguntó: "falso" que ya hayas completado la transformación).
> 5. Digitalizar es un **proceso**, no un producto. Dos preguntas guía: **¿qué** digitalizar y **para qué**? No recojas datos "por recoger".

### 2.2 IT vs OT
| | **IT** (Information Technology) | **OT** (Operation Technology) |
|---|---|---|
| Qué hace | **Gestiona, almacena, procesa y comunica información** | **Controla y supervisa procesos físicos** |
| Ejemplos | ERP, CRM, bases de datos, aplicaciones, **servidores**, redes | **PLC**, **sensores**, **robots industriales**, **máquinas CNC**, **SCADA** |
| Entorno | Oficinas, entornos controlados | Planta, entornos duros (temperatura, humedad) |
| Seguridad | Prioriza **confidencialidad** | Prioriza **disponibilidad** (y la integridad de la funcionalidad de la maquinaria) |
| Normativa | Regulaciones generales | Normativas **específicas de cada sector** |
- El criterio es **qué hace** (gestionar vs recoger/controlar), no dónde está: un ERP puede estar ligado a producción y sigue siendo IT. Verbos: **IT = gestionar y procesar; OT = recoger datos y controlar**.
- **Convergencia IT/OT:** que los datos de la planta lleguen a los sistemas de gestión. "El problema de la digitalización es que la información de OT no llegue a IT." **Beneficios:** visión global de los procesos, más eficiencia, decisiones inmediatas, mejor gestión de riesgos y detección anticipada de incidencias, más innovación. En el simulacro, **no** es "independencia completa" (eso es lo contrario de converger).
- **Papel del técnico ASIR:** infraestructura de red y comunicaciones, seguridad, y guiar el proyecto. No configurarás robots, pero debes conocer las dos terminologías.

### 2.3 Revoluciones industriales
| | Hitos |
|---|---|
| **1.ª** | Mecanización, vapor (Watt), fábricas |
| **2.ª** | Producción en masa, electricidad, combustión, acero, petróleo |
| **3.ª** | Automatización, informática y robótica |
| **4.ª** | *Smart factory*, **IA, big data y nube**, toma de decisiones autónoma |
| **5.ª** (incipiente) | **Humano en el centro:** industria más **resiliente, sostenible y humana**; economía circular, producción personalizada |
- **Elementos de la Industria 4.0:** automatización, big data, análisis de datos (analítica/IA y análisis predictivo), **interconexión autónoma de sistemas**, **software en los productos** y paso a **prestar servicios**. **Sistema ciberfísico (CPS):** combina componentes físicos con capacidades digitales y de red (robot colaborativo, climatización inteligente).
- **Mantenimiento predictivo:** con sensores (temperatura, vibración) se detectan valores anómalos y se prevé la avería antes de que ocurra, en lugar de mantener solo por calendario.
- **Ventajas de digitalizar:** eficiencia operativa, calidad con control en tiempo real, flexibilidad, decisiones basadas en datos, mejor experiencia de cliente (**CRM**), reducción de costes a largo plazo, integración de la cadena de suministro e innovación.

## 3. Tema 2 · Tecnologías habilitadoras digitales (THD)
Se llaman **habilitadoras** porque **hacen posible o aceleran** la transformación digital: no son un fin, sino herramientas. Para cada una fíjate en **qué es, para qué sirve y dónde se aplica**.

| Tecnología | Qué es | Ejemplo |
|---|---|---|
| **IoT** | Conecta dispositivos físicos (sensores, actuadores) y recoge datos del entorno **en tiempo real** | Sensores de temperatura en una máquina |
| **Big data y analítica** | Almacena y analiza grandes volúmenes para detectar **tendencias, patrones y anomalías**. En el simulacro: la **veracidad** es comprobar la calidad y fiabilidad de los datos antes de analizarlos | Power BI (fuera de temario) |
| **IA** | Algoritmos que reconocen patrones, **predicen**, automatizan y aprenden; el **análisis predictivo** anticipa comportamientos, fallos o necesidades | Modelo que detecta piezas defectuosas |
| **Blockchain** | Registro **distribuido, verificable y difícil de modificar**; aporta **trazabilidad y confianza** entre varias partes | Seguir un producto del origen al consumidor |
| **Realidad aumentada / inmersiva** | Superpone información útil sobre el mundo real (gafas); mantenimiento, formación, asistencia técnica | Técnico con indicaciones sobre una máquina |
| **5G** | Red de **baja latencia** (respuesta casi inmediata) | Aplicaciones industriales en tiempo real |
| **Cobótica** | Robots **colaborativos** diseñados para trabajar junto a personas de forma segura y flexible | Robot colaborativo |
| **Gemelo digital** | Representación virtual de una máquina que recibe datos reales y permite simular mejoras antes de aplicarlas | Simular un cambio en la fábrica |
| **Ciberseguridad** | Garantiza **confidencialidad, integridad y disponibilidad (CID)**; **seguridad desde el diseño** (*security by design*) = integrar los requisitos desde el inicio, no solo tras un ataque | |
| **Impresión 3D, sistemas ciberfísicos** | Citadas en el temario | |
- **Las tecnologías no actúan solas, se combinan** (IoT recoge → big data analiza → IA predice).
- **Criterio de elección** (caso de la empresa industrial): 1) identificar el problema real; 2) proponer una o varias tecnologías; 3) valorar si es **adecuada, rentable y viable**. Averías → **sensores + analítica**; piezas defectuosas → **IA**; asistencia técnica → **realidad aumentada**; errores al preparar pedidos → **una pequeña aplicación con lectores de código de barras**, no IA avanzada ni robots (coste muy alto, sin los beneficios esperados). **"La mejor tecnología es la que resuelve la necesidad real, aporta valor y es viable."**
- **IA y sostenibilidad** (cierre del Tema 2): hay impacto ambiental real (electricidad de los centros de datos, agua, fabricación) y beneficios (optimizar consumo, reducir desperdicios). **Ni buena ni mala por sí misma: depende del uso.** Pregunta del profesional: ¿es necesaria, qué consume, qué aporta, hay alternativa mejor? Las cifras que se dijeron en el debate no están verificadas.

## 4. Tema 3 · Cloud y sistemas conectados
### 4.1 Definición y 5 características (NIST SP 800-145; "preguntable")
Modelo que permite acceso **ubicuo, cómodo y bajo demanda** a un conjunto compartido de recursos informáticos configurables.
| Característica | Idea |
|---|---|
| **Autoservicio bajo demanda** | El usuario aprovisiona sin intervención del proveedor |
| **Acceso amplio a la red** | Por redes estándar desde distintos dispositivos |
| **Agrupamiento de recursos** | Recursos compartidos entre varios clientes |
| **Elasticidad rápida** | Se escala hacia arriba y abajo, automática o bajo demanda |
| **Servicio medido** | El uso se monitoriza y registra |

### 4.2 Tipos de nube
| Tipo | Qué es | Ventaja / desventaja |
|---|---|---|
| **Pública** | Proveedor externo, recursos compartidos entre clientes | Bajo coste inicial y escalable / menos control |
| **Privada** | Uso exclusivo de una organización (hospitales, bancos) | Control y cumplimiento / más coste |
| **Híbrida** | Pública + privada (datos críticos en la privada, el resto en la pública) | Equilibrio / complejidad |
| **De comunidad** | Compartida por varias organizaciones con normativas comunes (sanidad pública, universidades) | Coste compartido / escalabilidad limitada |
- **Ventajas del cloud:** menor inversión inicial, pago por cuota, **trabajo colaborativo**, escalabilidad. **Desventaja:** dependencia de Internet. **Servidor propio vs nube:** propio = inversión alta, control total, responsabilidad toda tuya; nube = inversión baja, cuota periódica, responsabilidad compartida según el modelo.

### 4.3 Modelos de servicio (la clase los trató; el temario, apenas)
- **IaaS:** el proveedor da servidores, almacenamiento, red y virtualización; **tú instalas y administras del sistema operativo hacia arriba**. **PaaS:** entorno para desarrollar y desplegar tus aplicaciones. **SaaS:** aplicación completa lista para usar (un ERP del proveedor).
- **Qué sigue siendo tuyo aunque contrates SaaS:** usuarios y permisos, cumplimiento normativo y protección de datos, buenas prácticas de contraseñas, y vigilar las copias del proveedor. "El proveedor se encarga de la infraestructura, pero la responsabilidad última sobre los datos es de la empresa."
- **Checklist al contratar:** qué incluye y qué modelo; disponibilidad y redundancia; tiempos de recuperación; copias; tarifas de escalado; **dependencia del proveedor (*vendor lock-in*)** y salida; gestión de usuarios; cumplimiento; integración; importe mensual.
- **¿VPN a un servidor propio = cloud?** No (es acceso remoto a infraestructura propia, no el servicio de un tercero con las 5 características).

### 4.4 Mist, edge, fog y cloud
| Capa | Dónde procesa | Frase del temario |
|---|---|---|
| **Mist** | En los propios sensores y microdispositivos | **Mist actúa** (decisiones sencillas, control autónomo aunque no haya conexión) |
| **Edge** | En el dispositivo o sistema **cercano al origen** | **Edge analiza** (cámara que analiza imágenes y solo avisa si detecta una anomalía) |
| **Fog** | **Nodo intermedio** entre dispositivos y nube, con más potencia que edge | **Fog coordina** (equipo que recibe datos de varios sensores, los resume y los envía a la nube) |
| **Cloud** | Centros de datos remotos; la mayor capacidad | **Cloud conecta y almacena** |
- Procesar cerca del origen reduce **latencia** y la dependencia de Internet. Una aplicación puede procesar datos críticos en edge y enviar información agregada a la nube.

## 5. Caso práctico: el ERP de las 5 tiendas (12/11)
Un cliente con varias tiendas compara renovar el servidor local con migrar el ERP a la nube. Lo que hay que concluir:
- **Compara costes recurrentes, riesgos y continuidad**, no solo el precio de partida; revisa garantías de recuperación, copias y disponibilidad.
- **"Migrar el ERP a la nube siempre es más conveniente" = ni verdadero ni falso: depende** (costes totales, disponibilidad, mantenimiento, seguridad, conectividad, contrato).
- **¿El proveedor asume automáticamente copias, permisos y protección de datos?** Depende: las copias, del contrato; los **permisos de usuario y la protección de datos siguen siendo tuyos**.
- **La IA o lo más nuevo no es siempre lo más adecuado**: a menudo basta una automatización convencional.
- **Incidencias típicas tras digitalizar:** vender productos que no están en el almacén; **fallo de Internet que para al personal** (hace falta un **plan B** para los procesos críticos); sensores cuyos datos nadie aprovecha. Prioriza las 3 más graves, decide qué solución aplica a cada una y define qué debe seguir funcionando.

## 6. Respuestas del simulacro (26/11, 30 preguntas; el examen real serán 20)
| Tema | Pregunta (resumida) | Respuesta |
|---|---|---|
| 1 | Qué distingue a la 4.ª revolución | **IA, análisis masivo de datos, fábricas inteligentes** |
| 1 | Orientación de la 5.ª | **Más resiliente, sostenible y centrada en el factor humano** |
| 1 | Sistema ciberfísico | Combina componentes físicos con capacidades digitales y de red |
| 1 | Prioridad de OT | **Disponibilidad** antes que confidencialidad |
| 1 | Ventaja de la convergencia | **Visión global y mejor capacidad de decisión** |
| 1 | CRM | **Mejora continua de la satisfacción del cliente** |
| 2 | Tecnologías habilitadoras | Herramientas que permiten o aceleran la transformación de procesos |
| 2 | 5G para respuesta casi inmediata | **Baja latencia** |
| 2 | Comprobar calidad de los datos | **Veracidad** |
| 2 | Blockchain | **Trazabilidad** |
| 2 | IA predictiva | Anticipar comportamientos, fallos o necesidades |
| 2 | Indicaciones sobre una máquina real | **Realidades inmersivas (RA/mixta)** |
| 2 | Robot colaborativo | **Cobótica** |
| 2 | Réplica virtual de una máquina | **Gemelo digital** |
| 2 | Seguridad desde el diseño | Integrar ciberseguridad desde el inicio |
| 2 | 3 propiedades de la ciberseguridad | **Confidencialidad, integridad y disponibilidad** |
| 3 | Característica NIST | **Elasticidad rápida** |
| 3 | Recursos compartidos de un proveedor externo | **Nube pública** |
| 3 | Privada + recursos públicos | **Nube híbrida** |
| 3 | Varias organizaciones con normativas similares | **Nube de comunidad** |
| 3 | Cámara que analiza en un dispositivo cercano | **Edge** |
| 3 | Equipo intermedio que resume antes de la nube | **Fog** |
| 3 | Migrar y creer que ya no hay que proteger la información | **Falso:** los accesos y la responsabilidad sobre los datos siguen siendo de la empresa |

## 7. Trampas y puntos débiles
- **Edge, fog y mist:** una alumna propuso "mist" donde el profesor dijo "fog" en una pregunta y la corrección quedó confusa. Usa la frase "**mist actúa, edge analiza, fog coordina, cloud conecta y almacena**".
- Confundir **digitalizar con comprar tecnología**; confundir **IT con OT** por el lugar en vez de por la función; olvidar que **OT prioriza la disponibilidad**.
- Creer que la nube "se encarga de todo" (los permisos y los datos siguen siendo tuyos); marcar como cloud un **VPN a un servidor propio**; elegir "lo más moderno" cuando la pregunta pide "lo más adecuado".

## 8. Pendiente y sin confirmar
- **Letras de las preguntas 6, 7, 22 y 29** del simulacro (audio cortado): solo consta el concepto, recogido arriba.
- **Edge/fog/mist** en la pregunta 26: sin cerrar cuál pedía exactamente.
- **Examen "solo tipo test":** confirmado por el profesor el 12/11, pero él mismo dijo que "no depende de él"; si el departamento cambia el formato, lo avisará.
- **IaaS/PaaS/SaaS:** el profesor dijo que el temario "lo menciona", pero en `dig_tema01-03` solo aparece la palabra SaaS una vez; aun así puede caer por lo que dijo en clase.
- **Fecha del examen presencial** (13-23 de mayo): según el calendario que mostró; confirma en el aula. **Temas 4 y 5:** 2.º trimestre.
