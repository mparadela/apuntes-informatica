# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 5. Modelo de datos

Diseño · Apartado 10 de la propuesta técnica · RA2.h · 2º DAW

*El modelo de datos dice qué información guarda la aplicación y cómo se relaciona. No se inventa: sale de lo que ya habéis escrito (requisitos, historias, criterios de aceptación y respuestas del cliente). Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. De la historia a los datos

Cada sustantivo de una historia de usuario es una de tres cosas:

- **Entidad:** una cosa con datos propios (voluntaria, turno).
- **Atributo:** un dato de una cosa (la fecha del turno, el teléfono de la voluntaria).
- **Nada:** el medio, no el dato. El móvil es desde dónde se apunta; lo que importa es lo que se guarda.

## 2. Las piezas del modelo

- **Clave primaria (PK):** lo que identifica cada fila. Se subraya.
- **Clave foránea (FK):** el atributo que apunta a la clave de otra entidad.
- **Relación con cardinalidad** (1—1, 1—N, N—M) en los dos extremos. Se lee en voz alta en los dos sentidos: «una voluntaria se apunta a muchos turnos; un turno tiene muchas voluntarias».

Una relación N—M se resuelve con una entidad intermedia, que a menudo tiene datos propios.

## 3. Cuatro pruebas antes de darlo por bueno

1. **Un dato, un sitio.** Si el nombre de la voluntaria está en dos entidades, una sobra.
2. **Se puede cumplir.** Recorred una historia sobre el modelo: ¿dónde se guarda lo que pide su criterio de «algo va mal»?
3. **Se lee en voz alta.** Cada relación, en los dos sentidos y con su cardinalidad.
4. **Solo lo necesario.** Cada dato personal tiene una razón para estar. Es el no funcional de protección de datos.

Si el modelo os obliga a cambiar un requisito o una historia, se corrige en su apartado.

## 4. Errores comunes

- **Guardar lo que se puede calcular,** como las plazas libres: si se guarda y además se calcula, tarde o temprano no coinciden.
- **Una entidad por pantalla** en lugar de una por cosa con datos propios.
- **Relaciones sin cardinalidad** o con la cardinalidad en un solo extremo.
- **Datos personales «por si acaso».**

## La ficha, resuelta con Patitas

### 10.1 Entidades candidatas

| Sustantivo | De dónde sale | ¿Entidad, atributo o nada? | Si es atributo, ¿de qué? |
|---|---|---|---|
| Voluntaria | HU-01, HU-03 | Entidad | — |
| Coordinadora | HU-02 | Atributo: es un rol de una persona | PERSONA.rol |
| Turno | HU-01, RF-05 | Entidad | — |
| Plazas | RF-02, cliente | Atributo | TURNO.plazas |
| Paseo, limpieza | Cliente | Atributo (valores posibles) | TURNO.tipo |
| Apuntarse | HU-01 | Entidad intermedia: INSCRIPCION | — |
| Cuadrante | HU-02 | Nada: es una vista de turnos e inscripciones | — |
| Aviso | HU-03, RF-08 | Nada: es una acción; lo que se guarda es la fecha de la baja | — |
| Móvil | RNF-04 | Nada: el medio | — |
| Perro | Conversación con el cliente | Nada en esta versión: los turnos no se asignan por animal (Won't) | — |

### 10.2 Diagrama entidad-relación

```plaintext
PERSONA                      INSCRIPCION                    TURNO
─────────────                ─────────────────              ─────────────
id_persona (PK)  1 ──── N    id_persona (PK, FK)   N ──── 1 id_turno (PK)
nombre                       id_turno (PK, FK)              tipo
telefono                     fecha_inscripcion              fecha
correo                       fecha_baja                     franja
contrasena_hash                                             plazas
rol
```

Se lee: «una persona tiene muchas inscripciones; una inscripción es de una sola persona», «un turno tiene muchas inscripciones; una inscripción es de un solo turno». Entre las dos: una persona se apunta a muchos turnos y un turno tiene muchas personas (N—M).

### 10.3 Decisiones de modelado

| Decisión | Lo que hemos elegido | Por qué (y qué descartamos) | Origen |
|---|---|---|---|
| ¿Cómo se guarda quién va a cada turno? | Una entidad INSCRIPCION | Permite guardar cuándo se apuntó y cuándo se borró. Descartado: una lista de nombres dentro del turno (rompe «un dato, un sitio») | HU-01, HU-03 |
| ¿Se guardan las plazas libres? | No: se guardan las plazas totales y las libres se calculan | Si se guardaran, habría que mantenerlas al día y podrían no coincidir | Equipo |
| ¿La coordinadora es otra entidad? | No: un atributo rol en PERSONA | Las dos entran igual; solo cambia lo que pueden hacer | RF-07 |
| ¿Qué pasa con una inscripción cuando alguien se borra? | Se guarda la fecha de baja | El cuadrante tiene que avisar de las bajas de las últimas 24 h (HU-02, CA2) | HU-02 |

### 10.4 Recorrido de una historia sobre el modelo

| Historia | Paso del criterio | Qué se lee o se crea, y en qué entidad |
|---|---|---|
| HU-01 · CA1 | La voluntaria pulsa «Apuntarme» en un turno con plazas | Se lee TURNO.plazas y se cuentan las INSCRIPCION activas de ese turno; como hay sitio, se crea una INSCRIPCION |
| HU-01 · CA2 | El turno está completo | Mismo recuento; inscripciones activas = plazas, así que no se crea nada |
| HU-01 · CA3 | Ya estaba apuntada | La clave (id_persona, id_turno) ya existe: no se puede crear otra igual |

### 10.5 Datos personales

| Atributo | ¿Hace falta? | Razón | RNF |
|---|---|---|---|
| PERSONA.nombre | Sí | Aparece en el cuadrante | RNF-02 |
| PERSONA.telefono | Sí | La coordinadora llama si alguien falta. Solo lo ve ella | RNF-02 |
| PERSONA.correo | Sí | Acceso y avisos | RNF-01, RNF-02 |
| Fecha de nacimiento | No | Ninguna historia la usa: no se guarda | RNF-02 |

## Plantilla para vuestro trabajo

**10.1 Entidades candidatas** (mínimo ocho filas)

| Sustantivo | De dónde sale (RF, HU, cliente) | ¿Entidad, atributo o nada? | Si es atributo, ¿de qué entidad? |
|---|---|---|---|
| | | | |

**10.2 Diagrama entidad-relación:** en papel y fotografiado o con la herramienta que prefiráis. Entidades con sus atributos, PK subrayada, FK señaladas y cardinalidad en los dos extremos.

**10.3 Decisiones de modelado** (mínimo tres)

| Decisión (la pregunta) | Lo que habéis elegido | Por qué (y qué descartáis) | Origen |
|---|---|---|---|
| | | | |

**10.4 Recorrido de una historia sobre el modelo**

| Historia | Paso del criterio (CA1 o CA2) | Qué se lee o se crea, y en qué entidad |
|---|---|---|
| | | |

**10.5 Datos personales**

| Atributo (y entidad) | ¿Hace falta? | Razón | RNF relacionado |
|---|---|---|---|
| | | | |
