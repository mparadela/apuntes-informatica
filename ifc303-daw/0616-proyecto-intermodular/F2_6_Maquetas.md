# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 6. Maquetas de interfaz

Diseño · Apartado 11 de la propuesta técnica · RA2.h · 2º DAW

*Una maqueta es un boceto de pantalla para ponerse de acuerdo antes de programar. Cambiar un dibujo es barato; cambiar código, no. Las pantallas salen de las historias y los datos que muestran, del modelo de datos. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. Qué es y qué no es una maqueta

- **Qué es:** un boceto de una pantalla, con cajas, textos y botones y datos ficticios. A mano y fotografiado, o con una herramienta sencilla.
- **Para qué sirve:** para que el cliente y el equipo vean lo mismo antes de programar.
- **Qué no es:** ni el diseño final (colores, logotipos, tipografías) ni código. Si se entiende sin explicarla, está bien.

Una maqueta responde a una pregunta: ¿qué ve y qué puede hacer la persona en este momento?

## 2. Qué lleva cada pantalla

1. **Nombre y quién la usa.**
2. **Qué historia o requisito cumple.**
3. **Qué datos muestra o pide.** Atributos del modelo: si falta uno, el modelo está incompleto.
4. **Qué acciones ofrece.**
5. **Qué ve la persona cuando algo va mal:** el criterio de «algo va mal» de la historia.

## 3. Pensar en el uso real

Dónde y cómo se va a usar: el dispositivo, las prisas, la conexión, cuántos datos hay que recorrer, la accesibilidad que pedisteis en los no funcionales. La maqueta tiene que reflejar lo que decidisteis y comprobasteis en la viabilidad.

## 4. Errores comunes

- **Pantallas bonitas que no cumplen ninguna historia.**
- **Solo el estado normal.** ¿Qué ve la persona cuando el turno está completo o no hay conexión?
- **Datos que no están en el modelo.**
- **Diseñar para el ordenador** lo que se va a usar en el móvil.
- **Datos reales en la maqueta.**

## La ficha, resuelta con Patitas

### 11.1 Pantallas clave

| Pantalla | Quién la usa | Historia o RF | Datos del modelo | Acciones |
|---|---|---|---|---|
| Acceso | Todas las personas | RF-07 | PERSONA.correo, contraseña | Entrar |
| Turnos libres | Voluntarias | HU-01 | TURNO.tipo, fecha, franja, plazas (libres calculadas) | Apuntarme |
| Mis turnos | Voluntarias | HU-03 | TURNO.tipo, fecha, franja | No puedo ir |
| Cuadrante del día | Coordinadora | HU-02 | TURNO, PERSONA.nombre, INSCRIPCION.fecha_baja | Cambiar de día · ver teléfono |

### 11.2 Maquetas (estado normal y con error)

```plaintext
┌─ Turnos libres ────────────────┐      ┌─ Turnos libres ────────────────┐
│ Sábado 14                      │      │ Sábado 14                      │
│ ┌────────────────────────────┐ │      │ ┌────────────────────────────┐ │
│ │ Paseo · 10:00-12:00        │ │      │ │ Paseo · 10:00-12:00        │ │
│ │ Quedan 2 plazas            │ │      │ │ ⚠ Este turno ya está       │ │
│ │            [ Apuntarme ]   │ │      │ │   completo                 │ │
│ └────────────────────────────┘ │      │ │            [ Completo ]    │ │
│ ┌────────────────────────────┐ │      │ └────────────────────────────┘ │
│ │ Limpieza · 17:00-19:00     │ │      │                                │
│ │ Queda 1 plaza              │ │      │                                │
│ │            [ Apuntarme ]   │ │      │                                │
│ └────────────────────────────┘ │      │                                │
│ Domingo 15  ▸                  │      │                                │
└────────────────────────────────┘      └────────────────────────────────┘
        Estado normal (CA1)                    Turno completo (CA2)
```

```plaintext
┌─ Cuadrante · sábado 14 ────────┐
│ Paseo 10:00-12:00   3/4        │
│   Ana R. · Luis M. · Sara P.   │
│   ⚠ 1 baja de última hora      │
│ Limpieza 17:00-19:00  2/2      │
│   Marta G. · Pablo S.          │
│ ◂ Viernes        Domingo ▸     │
└────────────────────────────────┘
  Cuadrante con aviso (HU-02, CA2) · nombres inventados
```

### 11.3 Recorrido de una historia sobre las maquetas

| Historia | Paso | Pantalla | Qué ve y qué hace la persona |
|---|---|---|---|
| HU-01 · CA1 | Entra en la aplicación | Acceso | Escribe su correo y contraseña y pulsa Entrar |
| HU-01 · CA1 | Busca un turno | Turnos libres | Ve los turnos del sábado con plazas y pulsa Apuntarme en el de paseo |
| HU-01 · CA1 | Comprueba | Mis turnos | Ve el paseo del sábado en su lista |
| HU-01 · CA2 | Intenta apuntarse a uno lleno | Turnos libres | Ve «Este turno ya está completo» y el botón desactivado |

### 11.4 Decisiones de diseño

| Decisión | Lo que hemos elegido y por qué | Alternativa descartada | Origen |
|---|---|---|---|
| ¿Cómo se muestran los turnos? | Una lista por días: en el móvil se lee de arriba abajo y hay pocos turnos al día | Un calendario mensual: en el móvil no se lee y hay que tocar mucho | RNF-06 |
| ¿Se confirma antes de borrarse? | Sí, con un segundo toque: borrarse por error deja un hueco en el turno | Borrar con un solo toque | HU-03 |
| ¿Qué se ve sin conexión? | «Sin conexión: no se ha guardado», nunca un falso «hecho» | Guardar y enviar después: más complejo y confuso | Viabilidad (P1) |

## Plantilla para vuestro trabajo

**11.1 Pantallas clave** (entre tres y cuatro)

| Pantalla | Quién la usa | Historia o RF que cumple | Datos del modelo que muestra o pide | Acciones |
|---|---|---|---|---|
| | | | | |

**11.2 Maquetas:** una por pantalla, con su nombre, en estado normal (CA1) y con error (CA2). Datos siempre ficticios.

**11.3 Recorrido de una historia sobre las maquetas**

| Historia | Paso del criterio (CA1 o CA2) | Pantalla | Qué ve y qué hace la persona |
|---|---|---|---|
| | | | |

**11.4 Decisiones de diseño** (mínimo dos)

| Decisión (la pregunta) | Lo que habéis elegido y por qué | Alternativa descartada | Origen |
|---|---|---|---|
| | | | |
