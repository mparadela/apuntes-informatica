# 0616 · Proyecto Intermodular (DAW)

## Fase 3 · 2. Recursos, personas y calendario

Planificación de la ejecución · RA3.b · RA3.f · 2º DAW

*Esta página explica el segundo apartado del plan de ejecución: a cada tarea de la lista le ponéis con qué se hace, quién la hace, cuánto cuesta en horas y cuándo, y comprobáis si todo cabe en el tiempo que tenéis de verdad. Los ejemplos siguen con Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. De dónde venís y a dónde vais

Ya tenéis dos cosas:

- En la **propuesta técnica**, los perfiles y las horas por fase, a grandes rasgos.
- En el **apartado 1** del plan, las tareas, en orden, con sus dependencias y lo que entra en el primer tramo.

Ahora bajáis a detalle: con qué, quién, cuánto y cuándo, sobre el calendario real. La pregunta de este apartado es una sola: **¿cabe el primer tramo en el tiempo que tenemos?** Si no cabe, se decide qué sale. La respuesta nunca es «trabajaremos más».

## 2. Recursos y logística de cada tarea

Los **recursos** de una tarea son lo que hace falta para hacerla: personas, herramientas, el entorno donde se hace y donde se prueba, datos y accesos. Tienen que ser concretos para *esa* tarea: «portátil» o «internet» no dicen nada.

La **logística** es lo que tiene que estar listo antes de empezar y no depende solo de vosotros: un acceso, un aparato, un entorno, unos datos. De cada cosa se anota quién la consigue y para cuándo. Contad con los periodos sin clase: lo que haya que pedir a otra persona, se pide antes.

### Ejemplo resuelto: Patitas

| Tarea | Qué necesita | Qué tiene que estar listo antes | Quién lo consigue y para cuándo |
|---|---|---|---|
| T3 · Apuntar a una persona en un turno (API) | Servidor web con PHP y MySQL en local, el repositorio, 20 voluntarios ficticios | T1 hecha (tablas) y los datos de prueba preparados | Los datos de prueba, la persona responsable de T1, antes de la primera sesión del tramo |
| T6 · Probar el recorrido con voluntarios inventados | Un móvil como el que usa la coordinadora y la aplicación desplegada en un servidor de pruebas | Saber qué móvil usa la coordinadora · servidor de pruebas montado | Una persona del equipo lo pregunta una semana antes de la prueba |

Fijaos en que preparar los datos de prueba aparece como algo que hay que hacer. No es un detalle: es una tarea más, con responsable y horas.

## 3. Quién y cuánto

Para cada tarea:

1. **Responsable.** Una persona que responde de que la tarea esté hecha. Una, no «todos».
2. **Revisa otra persona.** Si revisa quien la ha hecho, es como si no se revisara.
3. **Horas, no días.** Se estima en horas de trabajo. Si una tarea pasa de una sesión de trabajo, se parte. Y se dice de dónde sale la cifra: algo parecido que ya hicisteis, una prueba, o una suposición (que entonces va a «lo que no sabemos»).
4. **Repartir el riesgo.** Lo más arriesgado no lo lleva todo la misma persona. Si esa persona falta una semana, el proyecto no se puede parar.

| Tarea | Responsable | Revisa | Horas | De dónde sale la cifra |
|---|---|---|---|---|
| T4 · Pantalla de turnos libres | Persona B | Persona C | 3 | En otro módulo hicimos una pantalla de listado parecida y nos llevó unas dos horas; añadimos una por el botón y los mensajes de error |

### Cómo estimar si nunca lo habéis hecho

Es normal no saber cuántas horas lleva una tarea: nadie lo sabe con seguridad la primera vez. Estimar no es acertar, es dar una cifra razonada que después se compara con lo que pasó de verdad. Algunas formas de llegar a ella:

- **Comparar con algo que ya hicisteis.** Una práctica de otro módulo, un ejercicio parecido. «La última pantalla de listado nos llevó dos horas» es mejor punto de partida que cualquier número inventado.
- **Partir más.** Si no sabéis estimar una tarea, probablemente es demasiado grande. Partidla hasta que cada trozo sea algo que os podéis imaginar haciendo de principio a fin.
- **Tres cifras en vez de una.** Cuánto tardaríais si todo va bien, lo normal y si todo se complica. Una forma habitual de combinarlas es (optimista + 4 × normal + pesimista) / 6. Si las tres cifras están muy separadas, esa tarea es un riesgo y va a «lo que no sabemos».
- **Probar un rato.** Dedicad media hora a empezar la tarea más incierta y mirad cuánto habéis avanzado.
- **Medir y ajustar.** Durante la ejecución, anotad cuánto tarda de verdad cada tarea. Al acabar el primer tramo sabréis si estimáis por arriba o por abajo, y el segundo tramo se planifica con ese dato.

Si alguien no ha venido el día que se reparte, se le puede asignar igualmente y se marca «a confirmar con él o ella».

## 4. El calendario de verdad y la cuenta que tiene que cuadrar

El calendario se hace con las clases que de verdad hay, no con semanas ideales. Cada tramo de trabajo (sprint) tiene sus clases, y no todas rinden igual: la de planificación y la de revisión con el cliente dejan menos tiempo para producir. Si cada clase empieza con un rato de teoría, eso también se descuenta.

La **capacidad** de un tramo es:

> horas útiles en clase de todo el equipo + horas reales fuera de clase de todo el equipo − holgura para imprevistos (entre un 20 % y un 30 %)

La suma de las horas estimadas de las tareas del tramo tiene que caber ahí.

### Ejemplo resuelto: el primer tramo de Patitas

Equipo de tres personas, tramo de cuatro clases de una hora con unos 40 minutos útiles cada una. En el apartado 1 dejaron en el primer tramo las tareas T1 a T7 y T9.

| Concepto | Cuenta | Horas (equipo) |
|---|---|---|
| Horas útiles de clase | 4 clases × 40 min × 3 personas | 8 h |
| + Horas fuera de clase | 1 h por semana × 2 semanas × 3 personas | + 6 h |
| = Capacidad | | = 14 h |
| − Holgura del 25 % | ausencias, imprevistos, lo que falla a la primera | − 3,5 h |
| = Horas planificables | | = 10,5 h |
| Tareas T1-T7 y T9 | 1 + 1,5 + 2 + 3 + 1 + 1,5 + 2 + 0,5 | 12,5 h → **no cabe** |
| Qué sale y a dónde va | T7 (inicio de sesión, 2 h) pasa al segundo tramo; mientras, se prueba con un usuario fijo de pruebas | 10,5 h → **cabe, justo** |

Fijaos en lo que *no* hicieron: subir las horas fuera de clase o quitar la holgura para que cuadrara. Sacaron una tarea y dijeron a dónde iba. Y si las horas no coinciden con las de la propuesta técnica, no pasa nada, pero hay que explicar por qué: ahora sabéis más que entonces.

Las horas fuera de clase son las de verdad, no las que quedarían bien. Lo que ponga el plan se verá después en el repositorio y en la bitácora.

## 5. Lo que no sabéis

Igual que en la lista de tareas, el apartado termina con lo que habéis supuesto, lo que depende de otra persona y las estimaciones de las que menos os fiais. De cada cosa: a qué tarea afecta, de quién depende y si hay que pedirlo antes de empezar la ejecución.

## 6. Errores comunes

- **Recursos genéricos**: «ordenador, internet». Si sirve para cualquier tarea, no dice nada de esta.
- **Responsable: «todos».** Cuando todos son responsables, nadie lo es.
- **Estimar en días o en «una semana».** Una semana de calendario no son horas de trabajo.
- **Cuadrar la cuenta con horas fuera de clase imaginarias.** Si la capacidad solo cuadra suponiendo que todos trabajaréis muchas horas en casa, no cuadra.
- **Olvidar la holgura.** Algo va a fallar; la holgura es lo que permite que no se caiga todo el tramo.
- **Usar IA para estimar o repartir y no comprobarlo.** Las cifras tienen que salir de vuestras tareas y de vuestro calendario. Anotad en la bitácora qué ha aportado la IA y qué habéis decidido vosotros.

> ⚠️ Todo el desarrollo y las pruebas se hacen con datos ficticios. Preparar esos datos es una tarea más: tiene responsable y horas.

## La ficha, resuelta con Patitas

Así queda el apartado completo para el primer tramo de Patitas, con las tareas del apartado 1.

### 2.1 Recursos y logística por tarea

| Tarea | Qué necesita | Qué tiene que estar listo antes | Quién lo consigue | Para cuándo |
|---|---|---|---|---|
| T1 | MySQL en local, el repositorio, un script con voluntarios y turnos ficticios | — | — | — |
| T3 | PHP y MySQL en local, el repositorio | T1 hecha y los datos de prueba cargados | Persona A (responsable de T1) | Primera clase del tramo |
| T4 | La maqueta de la pantalla, un móvil o el navegador en modo móvil | La API de T2 y T3 funcionando | Personas B y C | Final de la primera semana |
| T6 | Un móvil como el de la coordinadora, la aplicación en un servidor de pruebas | Saber qué móvil usa · servidor de pruebas montado | Persona C | Una semana antes de la prueba |
| T9 | Acceso a un servidor que pueda enviar correo, una cuenta de correo del equipo | Pedir los datos de acceso al servidor | Persona A | Antes de empezar el tramo |

### 2.2 Personas y tiempos

| Tarea | Responsable | Revisa | Horas | Tramo | De dónde sale la cifra |
|---|---|---|---|---|---|
| T1 | A | B | 1 | 1 | Tablas parecidas en la práctica de bases de datos de primero |
| T2 | B | C | 1,5 | 1 | Una consulta y una ruta de API; suposición |
| T3 | C | A | 2 | 1 | Como T2, más comprobar las plazas |
| T4 | B | C | 3 | 1 | Una pantalla de listado nos llevó 2 h en otro módulo; +1 por el botón y los mensajes |
| T5 | C | B | 1 | 1 | Suposición: es una comprobación y un mensaje |
| T6 | C | A | 1,5 | 1 | Recorrer los criterios de aceptación con los datos de prueba |
| T7 | A | B | 2 | 2 | Seguimos un tutorial de inicio de sesión y nos llevó algo menos de 2 h |
| T9 | A | C | 0,5 | 1 | Prueba de media hora: si no sale, es un problema y lo sabremos pronto |

Lo más incierto (T9) y lo más grande (T4) no los lleva la misma persona.

### 2.3 Calendario real y capacidad

| Tramo | Clases | Minutos útiles por persona | Horas fuera de clase por persona | Tareas previstas |
|---|---|---|---|---|
| Primer tramo | Planificación · trabajo · revisión con el cliente · trabajo | 4 × 40 min | 2 h (1 por semana) | T1-T6, T9 |
| Segundo tramo | Planificación · trabajo · trabajo · revisión con el cliente | 4 × 40 min | 2 h | T7, T8, T10 |

La cuenta del primer tramo es la del ejemplo de arriba.

### 2.4 Lo que no sabemos

| Qué no sabemos o suponemos | Tareas | De quién depende | ¿Hay que pedirlo antes de empezar? |
|---|---|---|---|
| Si nos darán acceso a un servidor que envíe correo a tiempo | T9 | De quien lleva el servidor | Sí |
| T4 es la estimación menos fiable: entre 2 y 5 horas | T4 | De nosotros | No: se mide en la primera semana |
| Si la coordinadora puede venir a la revisión del tramo | — | De la coordinadora | Sí |

## Plantilla para vuestro plan

Copiad estas tablas en vuestro propio documento y rellenadlas con vuestro proyecto. Escribid las operaciones de la cuenta, no solo el resultado.

**2.1 Recursos y logística por tarea**

| Tarea | Qué necesita | Qué tiene que estar listo antes | Quién lo consigue | Para cuándo |
|---|---|---|---|---|
| | | | | |

**2.2 Personas y tiempos**

| Tarea | Responsable | Revisa | Horas | Tramo | De dónde sale la cifra |
|---|---|---|---|---|---|
| | | | | | |

**2.3 Calendario real y capacidad**

| Tramo | Clases | Minutos útiles por persona | Horas fuera de clase por persona | Tareas previstas |
|---|---|---|---|---|
| Primer tramo | | | | |
| Segundo tramo | | | | |

| Concepto | Cuenta | Horas (equipo) |
|---|---|---|
| Horas útiles de clase | | |
| + Horas fuera de clase | | |
| = Capacidad | | |
| − Holgura (% y por qué) | | |
| = Horas planificables | | |
| Suma de horas de las tareas del tramo | | |
| ¿Cabe? Si no, qué sale y a dónde va | | |

**2.4 Lo que no sabemos**

| Qué no sabemos o suponemos | Tareas | De quién depende | ¿Hay que pedirlo antes de empezar? |
|---|---|---|---|
| | | | |
