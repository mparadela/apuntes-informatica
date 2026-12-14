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
| T6 · Probarlo en el móvil de la coordinadora | Un móvil como el que usa la coordinadora y la aplicación desplegada en un servidor de pruebas | Pedir a la coordinadora que nos deje probar en su móvil · servidor de pruebas montado | Una persona del equipo se lo pide una semana antes de la prueba |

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

Equipo de tres personas, tramo de cuatro clases de una hora con unos 40 minutos útiles cada una.

| Concepto | Cuenta | Horas (equipo) |
|---|---|---|
| Horas útiles de clase | 4 clases × 40 min × 3 personas | 8 h |
| + Horas fuera de clase | 1 h por semana × 2 semanas × 3 personas | + 6 h |
| = Capacidad | | = 14 h |
| − Holgura del 25 % | ausencias, imprevistos, lo que falla a la primera | − 3,5 h |
| = Horas planificables | | = 10,5 h |
| Tareas T1 a T6 | 1 + 1,5 + 2 + 3 + 1 + 1,5 | 10 h → **cabe** |

Si la suma hubiera dado 13 h, no cabe: se saca algo del tramo (por ejemplo, lo que sea Should y no Must) y se dice a dónde va. Y si las horas no coinciden con las de la propuesta técnica, no pasa nada, pero hay que explicar por qué: ahora sabéis más que entonces.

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

## Ficha de trabajo

La ficha tiene cuatro bloques: 2.1 Recursos y logística por tarea · 2.2 Personas y tiempos · 2.3 Calendario real y capacidad · 2.4 Lo que no sabemos. Se rellena en equipo y no se entrega: el reparto, las horas y el calendario son decisiones del equipo y pueden coincidir; la explicación de por qué se ha decidido así la escribe cada persona en su propio plan.

- Descarga: [Ficha · Apartado 2 · Recursos, personas y calendario (.docx)](ifc303-daw/0616-proyecto-intermodular/descargas/F3_2_Ficha_recursos_personas_calendario.docx ':ignore')

<details>
<summary><strong>Para docentes: cómo se trabaja este apartado en clase</strong></summary>

**Qué necesita el grupo antes de empezar.** La lista de tareas del apartado 1 y los perfiles y horas de la propuesta técnica. Si algún equipo llega sin lista, que trabaje solo con las tareas del primer tramo, aunque sean pocas.

**Una sesión de 55 minutos.**

| Minutos | Qué |
|---|---|
| 0-5 | Dónde estamos: de la lista de tareas al plan |
| 5-17 | Teoría con el mismo ejemplo de otra aplicación que en el apartado 1: recursos, personas, calendario y la cuenta de capacidad |
| 17-42 | Trabajo en equipo: 2.1 recursos y logística (8 min), 2.2 personas y tiempos (9 min), 2.3 calendario y capacidad (8 min). Primero el primer tramo |
| 42-49 | Puesta en común: ¿cabe o no cabe? |
| 49-55 | Cierre individual |

**Preguntas para la puesta en común.** ¿Qué necesitáis que no depende de vosotros, quién lo consigue y cuándo? ¿Qué tarea tiene la estimación más insegura y por qué? ¿Qué pasa si una persona falta una semana del tramo? ¿Qué habéis sacado para que quepa? ¿Por qué estas horas no coinciden con las de la propuesta técnica?

**Preguntas de cierre** (para la bitácora individual): la decisión más importante sobre el reparto o los tiempos y por qué; si usaron IA, qué hizo ella y qué hicieron ellos; cómo contarían a otra persona lo que han decidido.

**Qué suele pasar en clase.** El grupo no sabe cómo estimar horas de forma realista, porque nunca lo ha hecho. Conviene llevar preparada la parte de «Cómo estimar si nunca lo habéis hecho» y, sobre todo, insistir en que la estimación se va a comparar con lo real durante la ejecución: no se pide acertar, se pide una cifra razonada que se pueda corregir.

**Decisiones de diseño.**
- El calendario se hace sobre las clases reales del curso, con sus días de planificación y de revisión con el cliente ya colocados. Así la cuenta de capacidad no es un ejercicio abstracto.
- Se trabaja con detalle solo el primer tramo; el segundo se deja para casa o para el inicio de la ejecución. Con el tiempo de una sesión no da para todo, y planificar el segundo tramo con detalle antes de haber hecho el primero tiene poco sentido.
- Se pide escribir las operaciones de la cuenta, no solo el resultado: es lo que permite ver si la holgura y las horas fuera de clase son realistas.

</details>
