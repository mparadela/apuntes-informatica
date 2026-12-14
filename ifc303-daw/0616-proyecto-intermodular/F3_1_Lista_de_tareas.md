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

## La ficha, resuelta con Patitas

Así queda el apartado completo para Patitas, con todas las historias Must y una Should, no solo la del ejemplo. Leedlo como un modelo de razonamiento: vuestro proyecto tendrá otras tareas y otro orden.

### 1.1 Lista de tareas

| Nº | Tarea (verbo + resultado) | De qué sale | Hecha cuando… | Tamaño | Va después de |
|---|---|---|---|---|---|
| T1 | Crear las tablas de turnos e inscripciones | Modelo de datos | se cargan 20 voluntarios y dos semanas de turnos ficticios, y la base rechaza a la misma persona dos veces en un turno | Media | — |
| T2 | Listar los turnos con plazas libres (API) | Historia «apuntarse» · pieza API | con los datos de prueba devuelve solo los turnos con plazas | Pequeña | T1 |
| T3 | Apuntar a una persona en un turno (API) | Historia «apuntarse» · pieza API | la inscripción se guarda y el turno tiene una plaza menos | Media | T1 |
| T4 | Pantalla de turnos libres con botón «Apuntarme» | Historia «apuntarse» · maqueta | otra persona del equipo se apunta desde el móvil sin ayuda | Grande | T2, T3 |
| T5 | Impedir apuntarse a un turno completo | Criterio «algo va mal» | con el turno lleno sale un aviso y no se guarda nada | Pequeña | T4 |
| T6 | Probar el recorrido con voluntarios inventados | Criterios de aceptación · protección de datos | los criterios de la historia se cumplen con datos ficticios | Pequeña | T5 |
| T7 | Iniciar sesión con usuario y contraseña | Requisito no funcional de seguridad | con una contraseña errónea no entra; con la buena llega a sus turnos | Media | T1 |
| T8 | Cuadrante de la coordinadora: quién va a cada turno | Historia «ver el cuadrante» · maqueta | la coordinadora ve el día completo con nombres sin tocar la base | Grande | T3, T7 |
| T9 | Prueba mínima: enviar un correo desde el servidor | Riesgo del aviso por correo | llega un correo de prueba a una cuenta del equipo | Pequeña | — |
| T10 | Borrarse de un turno (API y botón) | Historia «borrarse» | la plaza vuelve a quedar libre | Media | T3 |
| T11 | Avisar a la coordinadora de una baja con menos de 24 h | Historia «aviso» (Should) | al borrarse alguien, le llega un correo con el turno y el nombre | Media | T9, T10 |

### 1.2 Orden y por qué

| Orden | Tareas | Por qué van aquí | Motivo |
|---|---|---|---|
| 1 | T1 · T9 | Todo depende de las tablas. El correo es lo que menos sabemos si funciona: si falla, queda tiempo para buscar otra vía | Dependencia · riesgo |
| 2 | T2 · T3 · T7 | Tres personas a la vez, cada una sobre lo que ya hay. El acceso protege datos personales | Dependencia · valor |
| 3 | T4 | Con ella una voluntaria ya puede apuntarse: es lo primero que el cliente puede usar | Valor |
| 4 | T5 · T6 | Cierran la historia principal con su caso de error y su prueba | Valor |
| 5 | T8 · T10 | Los otros Must: sin cuadrante, la coordinadora sigue con el papel | Valor |
| 6 | T11 | Es Should, y solo tiene sentido si T9 salió bien | Valor · dependencia |

### 1.3 Hasta dónde llegáis en el primer tramo

| Tramo | Tareas | Qué se puede enseñar al cliente al terminar |
|---|---|---|
| Primer tramo | T1-T7, T9 | Una voluntaria entra, ve los turnos libres y se apunta; si el turno está lleno, no la deja |
| Segundo tramo | T8, T10 | La coordinadora ve el cuadrante y las voluntarias pueden borrarse |
| Fuera, o solo si sobra tiempo | T11 | Aviso por correo de las bajas de última hora |

Es provisional: en el apartado 2, al hacer la cuenta de horas, se verá si cabe.

### 1.4 Lo que no sabemos

| Qué no sabemos o suponemos | Tareas a las que afecta | De quién depende | ¿Pregunta para el cliente? |
|---|---|---|---|
| Si el servidor de la protectora deja enviar correo | T9, T11 | De quien lleva el servidor | Sí |
| Cuántas plazas tiene cada turno y si es siempre igual | T1, T5 | De la coordinadora | Sí |
| Si la coordinadora mira el cuadrante en el móvil o en el ordenador | T8 | De la coordinadora | Sí |

## Plantilla para vuestro plan

Copiad estas tablas en vuestro propio documento y rellenadlas con vuestro proyecto. Añadid tantas filas como haga falta.

**1.1 Lista de tareas**

| Nº | Tarea (verbo + resultado) | De qué sale | Hecha cuando… | Tamaño | Va después de |
|---|---|---|---|---|---|
| T1 | | | | | |
| T2 | | | | | |

**1.2 Orden y por qué**

| Orden | Tareas | Por qué van aquí | Motivo: dependencia, valor o riesgo |
|---|---|---|---|
| 1 | | | |

**1.3 Hasta dónde llegáis en el primer tramo**

| Tramo | Tareas | Qué se puede enseñar al cliente al terminar |
|---|---|---|
| Primer tramo | | |
| Segundo tramo | | |
| Fuera, o solo si sobra tiempo | | |

**1.4 Lo que no sabemos**

| Qué no sabemos o suponemos | Tareas a las que afecta | De quién depende | ¿Pregunta para el cliente? |
|---|---|---|---|
| | | | |
