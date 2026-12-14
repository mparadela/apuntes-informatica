# 0616 · Proyecto Intermodular (DAW)

## Fase 3 · 1. La lista de tareas (backlog)

Planificación de la ejecución · RA3.a · 2º DAW

*Esta página explica el primer apartado del plan de ejecución: pasar de lo que habéis diseñado (qué tiene que hacer la aplicación) a la lista de trabajo que hay que hacer para construirla. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora de animales que recorre toda esta guía. No es vuestro proyecto: está para que veáis el razonamiento, no para copiar la solución.*

## 1. De dónde venís y a dónde vais

En la Fase 2 respondisteis a **qué** hay que construir y **si se puede**: la propuesta técnica, con sus requisitos, historias de usuario, modelo de datos, maquetas y arquitectura. En la Fase 3 respondéis a **cómo, quién y cuándo**. Eso es el plan de ejecución, y crece igual que creció la propuesta: un apartado por clase.

La lista de tareas es el primer apartado y es la base de todos los demás. Sobre ella pondréis después personas, horas, calendario, riesgos y costes. Si una tarea no está en la lista, nadie la va a planificar, y lo que no se planifica no se construye o se construye a última hora.

Nada de lo que hay aquí se inventa de cero. Las tareas salen de tres sitios que ya tenéis:

- Los requisitos **Must** del alcance (lo imprescindible del MoSCoW).
- Las **historias de usuario** con sus criterios de aceptación.
- Las **piezas** de la arquitectura (base de datos, API, interfaz…).

## 2. De una historia, varias tareas

Una historia de usuario dice qué quiere alguien. Una tarea dice qué hay que hacer para dárselo. Casi nunca coinciden uno a uno: una historia suele necesitar varias tareas, y cada tarea toca una pieza distinta.

### Ejemplo resuelto: Patitas

Historia: *«Como voluntaria, quiero apuntarme a un turno de paseo con plazas libres, para que la coordinadora sepa con quién cuenta ese día.»*

| Nº | Tarea | De qué sale |
|---|---|---|
| T1 | Crear las tablas de turnos e inscripciones | Modelo de datos |
| T2 | Listar los turnos con plazas libres (API) | Historia + pieza API |
| T3 | Apuntar a una persona en un turno (API) | Historia + pieza API |
| T4 | Pantalla de turnos libres con botón «Apuntarme» | Historia + maqueta |
| T5 | Impedir apuntarse a un turno completo | Criterio de aceptación «algo va mal» |
| T6 | Probarlo todo con voluntarios inventados | Criterio de aceptación + protección de datos |

Fijaos en T5: no la pide la historia en sí, la pide su criterio de aceptación de «algo va mal». Si escribisteis buenos criterios en la Fase 2, ahora os regalan tareas que si no se os olvidarían.

## 3. Cómo es una tarea buena

Cuatro comprobaciones para cada fila:

1. **Verbo + resultado.** Termina en algo que se puede comprobar. «Crear la tabla de turnos», no «base de datos».
2. **Cabe en una sesión de trabajo de una persona.** Si no cabe, se parte en dos.
3. **Sale de algo vuestro.** De una historia o de una pieza de la arquitectura. Si una tarea no sale de ninguna, o sobra la tarea o falta una historia. Y al revés: si una historia Must no tiene ninguna tarea, nadie la va a construir.
4. **Dice cuándo está hecha.** Una frase que diga cómo lo comprobaría *otra* persona.

| Tarea | ¿Buena? | Por qué |
|---|---|---|
| «Base de datos» | No | No tiene verbo ni resultado; no se sabe cuándo está acabada |
| «Hacer la app de turnos» | No | No cabe en una sesión: es el proyecto entero |
| «Crear la tabla de inscripciones» · hecha cuando: *se puede insertar una inscripción y no se admite la misma persona dos veces en el mismo turno* | Sí | Verbo, resultado, tamaño razonable y comprobación que puede hacer otra persona |

En este apartado cada tarea lleva también un **tamaño relativo** (pequeña, media o grande). Todavía sin horas ni nombres: eso es el apartado siguiente.

## 4. Qué va antes de qué: dependencias

Algunas tareas no pueden empezar hasta que otra esté hecha. Eso es una **dependencia**. Con el ejemplo de Patitas:

```plaintext
T1 Tablas ──┬──> T2 Listar libres ──┐
            └──> T3 Apuntarse ──────┼──> T4 Pantalla ──> T5 Impedir completo ──> T6 Probar
```

Cada flecha se lee «esto no empieza hasta que lo otro esté». T2 y T3 dependen de T1 pero no la una de la otra: dos personas pueden hacerlas a la vez. Ver esto pronto es lo que permite repartir el trabajo sin que nadie se quede esperando.

En la lista se anota en una columna «Va después de (nº)». Si una tarea no depende de ninguna, se deja en blanco.

## 5. Qué hacer primero: valor y riesgo

Con las dependencias sabéis lo que *no puede* ir antes. Para decidir lo que *debe* ir antes hay dos criterios más:

- **Valor:** lo que el cliente necesita para poder usar la aplicación. Primero los Must.
- **Riesgo:** lo que no sabéis si va a funcionar. Se prueba pronto, con una versión mínima, no al final.

Cada posición de la lista se justifica con uno de los tres motivos: **dependencia, valor o riesgo**.

En Patitas, avisar por correo a la coordinadora cuando alguien se borra de un turno a última hora es un Should, no un Must. Pero si nadie sabe aún si el servidor de la protectora permite enviar correo, la prueba mínima de enviar un correo va pronto, aunque no sea lo más vistoso. Si sale mal en la primera semana hay tiempo de buscar otra vía; si sale mal la última, no.

## 6. El primer corte y lo que no sabéis

La lista termina con dos decisiones más:

- **Hasta dónde llegáis en el primer tramo de la ejecución.** Qué tareas entran, qué podríais enseñar al cliente al terminarlo, qué queda para el segundo tramo y qué queda fuera o solo si sobra tiempo. Es provisional: se afina cuando tengáis horas y personas.
- **Lo que no sabéis.** Lo que habéis supuesto, lo que depende de otra persona y las tareas que no sabéis si funcionan, cada cosa con la tarea a la que afecta. Si depende del cliente, es una pregunta para él y vuelve a la propuesta técnica como hipótesis.

## 7. Errores comunes

- **Quedarse en la primera tarea.** «Crear la base de datos» y poco más. Preguntaos: si hoy terminamos esta tarea, ¿podemos entregar la aplicación? Si no, ¿qué falta? Recorred vuestros requisitos y vuestras historias uno a uno: cada uno tiene que acabar en alguna tarea.
- **Copiar las historias como si fueran tareas.** Una historia es lo que quiere alguien; una tarea es trabajo concreto sobre una pieza.
- **Olvidar las tareas que no se ven**: crear las tablas, preparar datos de prueba, probar. Si no están en la lista, no tienen tiempo asignado.
- **Dejar lo incierto para el final** porque «ya veremos». Lo incierto va pronto.
- **Ordenar por gusto** (lo más divertido primero) sin poder decir si el motivo es dependencia, valor o riesgo.
- **Usar IA para sacar la lista y no revisarla.** Si la usáis, comprobad que cada tarea sale de una historia vuestra y anotad en la bitácora qué ha aportado la IA y qué habéis decidido vosotros.

> ⚠️ Todo el desarrollo y las pruebas se hacen con datos ficticios. En ningún momento se usan datos personales reales.

## Ficha de trabajo

La ficha tiene cuatro bloques: 1.1 Lista de tareas · 1.2 Orden y por qué · 1.3 Hasta dónde llegáis en el primer tramo · 1.4 Lo que no sabemos. Se rellena en equipo y no se entrega: cada persona pasa lo decidido a su propio plan de ejecución, con sus palabras.

- Descarga: [Ficha · Apartado 1 · Lista de tareas (.docx)](ifc303-daw/0616-proyecto-intermodular/descargas/F3_1_Ficha_lista_de_tareas.docx ':ignore')

<details>
<summary><strong>Para docentes: cómo se trabaja este apartado en clase</strong></summary>

**Qué necesita el grupo antes de empezar.** La propuesta técnica cerrada: alcance con Must, historias con criterios de aceptación y piezas de la arquitectura. Si llegan sin eso, la lista de tareas sale inventada.

**Una sesión de 55 minutos.**

| Minutos | Qué |
|---|---|
| 0-8 | Dónde estamos: de la propuesta técnica al plan de ejecución |
| 8-18 | Teoría con un ejemplo de *otra* aplicación (historia → tareas, tarea buena, dependencias, valor y riesgo) |
| 18-40 | Trabajo en equipo: 1.1 lista (10 min), 1.2 orden (7 min), 1.3 primer corte (5 min) |
| 40-48 | Puesta en común con preguntas «¿y si…?» |
| 48-55 | Cierre individual |

**Preguntas para la puesta en común.** ¿Qué se bloquea si esta tarea se retrasa una semana? ¿Por qué esta primera y no esta otra? ¿Cuál es la más arriesgada y por qué no está al final? ¿Qué dos tareas pueden hacer dos personas a la vez? ¿Qué dejaríais fuera del primer tramo si falta tiempo? Lo que no sepan responder va al bloque 1.4.

**Preguntas de cierre** (para la bitácora individual): la decisión más importante sobre el orden y por qué; si usaron IA, qué hizo ella y qué hicieron ellos; cómo contarían a otra persona lo que han hecho hoy.

**Decisiones de diseño.**
- El ejemplo de la teoría es siempre de otra aplicación, para que no copien la solución de su propio proyecto.
- En esta sesión no se ponen horas ni personas. Separarlo obliga a pensar primero *qué* hay que hacer y después *quién y cuánto*, y evita que el reparto condicione la lista.
- La ficha se piensa en equipo y cada persona redacta su propio plan. Así el reparto coincide dentro del equipo, pero cada uno tiene que poder explicarlo.

**Qué suele pasar en clase.** Al tener que listar *todas* las tareas, el grupo se bloquea: se queda en la inmediata y sin concretar («crear la base de datos») y no ve más allá. Lo que funcionó fue volver a explicar que las tareas salen de los requisitos funcionales, los no funcionales y las historias de usuario, y llevarlo a un caso extremo: «Si hoy creas la base de datos, ¿puedes entregar el proyecto?». La respuesta obvia (no) obliga a preguntarse qué falta, y de ahí sale el resto de la lista.

</details>
