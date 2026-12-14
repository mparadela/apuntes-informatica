# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 1. Del contexto al diseño: objetivos, alcance y el cliente

Diseño · RA2.a · RA2.c · RA2.d · 2º DAW

*En la Fase 1 entendisteis el contexto y lanzasteis una primera idea. En la Fase 2 decidís qué se va a construir exactamente y comprobáis si se puede. Para eso primero hay que preguntar bien. Esta página explica cómo funciona la propuesta técnica, cómo se fija un objetivo y un alcance que se puedan comprobar y cómo se prepara y se registra una entrevista con el cliente. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. La propuesta técnica: un documento que crece

El planteamiento técnico de la Fase 1 no se tira: se convierte en la **propuesta técnica**. Los seis primeros apartados son los que ya teníais, revisados con lo que diga el cliente, y cada tema de esta fase añade uno nuevo:

| Apartado | Qué contiene | Dónde se explica |
|---|---|---|
| 1-2 | Usuario objetivo y alcance (MoSCoW), revisados | Esta página |
| 3 | Lo que sabemos del cliente: hipótesis que seguís usando sin confirmar | Esta página |
| 4-6 | Origen de los datos, tipo de aplicación y stack provisional, revisados | Fase 1 · 4 y Viabilidad técnica |
| 7 | Requisitos funcionales | Requisitos funcionales |
| 8 | Historias de usuario y requisitos no funcionales | Historias de usuario |
| 9 | Viabilidad técnica | Viabilidad técnica |
| 10 | Modelo de datos | Modelo de datos |
| 11 | Maquetas | Maquetas |
| 12 | Arquitectura y stack justificado | Arquitectura y stack |
| 13 | Fases, recursos y presupuesto | Fases, recursos y presupuesto |
| 14-15 | Financiación y calidad | Financiación y calidad |
| Anexo | Respuestas del cliente o acta de la entrevista | Esta página |

Dos reglas para todo el documento: nada se pregunta dos veces (cada apartado parte de lo que ya tenéis) y, si algo no lo sabéis, se escribe como **hipótesis**, no como dato.

## 2. El ciclo de vida de un proyecto

Todo proyecto pasa por cinco momentos: **inicio** (objetivo, porqué y quién está implicado), **planificación** (fases, tareas, responsables, tiempos, costes y recursos), **ejecución** (desarrollar, coordinar, resolver incidencias, documentar), **seguimiento y control** (revisar plazos, detectar desviaciones, mantener la calidad) y **cierre** (entregar, comprobar objetivos, aprender). La propuesta técnica cierra el inicio y prepara la planificación.

## 3. El método 5W2H

Siete preguntas que todo proyecto tiene que poder contestar antes de construir: **qué** (what), **por qué** (why), **quién** (who), **cuándo** (when), **dónde** (where), **cómo** (how) y **cuánto** (how much). Las que no sabéis contestar son vuestros huecos, y muchos solo los puede llenar el cliente.

## 4. Objetivos y alcance que se puedan comprobar

Un objetivo vago no permite saber cuándo se ha conseguido:

- ✗ «Hacer una app para la protectora.»
- ✓ «Que cada persona voluntaria pueda apuntarse y borrarse de un turno desde su móvil, y que la coordinadora vea cada mañana quién va a cada turno sin copiar nada a mano.»

El **alcance** dice qué entra en esta versión y qué no. Se revisa con el MoSCoW de la Fase 1 a la luz de lo que diga el cliente: algo que era Should puede pasar a Must, y al revés.

## 5. Cómo preguntar a un cliente

| Sí | No |
|---|---|
| Preguntas abiertas: «¿Cómo hacéis…?» | Preguntas de sí o no que ya llevan la respuesta |
| Pedir ejemplos: «¿Me cuentas la última vez que…?» | Proponer la tecnología: «¿Queréis una app nativa?» |
| Confirmar: «Entonces, si lo he entendido bien…» | Preguntar lo que ya está dicho |
| Preguntar por los problemas, no por la solución | Dar por hecho lo que no os han dicho |

Cada pregunta lleva al lado **la decisión de diseño que depende de su respuesta**. Si no depende ninguna, sobra.

La entrevista se prepara con un **guion** (quién pregunta, quién toma nota, seis preguntas por orden y algunas de reserva) y se registra en un **acta** (pregunta, respuesta, qué cambia en el diseño, y lo que quedó pendiente). El acta va como anexo de la propuesta.

## 6. El apartado 3: lo que sabemos del cliente

Las respuestas del cliente van en el anexo, no se copian. En el apartado 3 va solo lo que usáis en el diseño **sin que el cliente lo haya confirmado**: cada hipótesis, de dónde sale y qué decisión depende de ella. Es la lista de riesgos de vuestro diseño.

## 7. Errores comunes

- **Un acta que solo copia respuestas,** sin decir qué cambia en el diseño.
- **Hipótesis escondidas:** cifras que nadie ha confirmado y que aparecen como datos.
- **Preguntar por la tecnología** en lugar de por el problema.
- **No revisar los apartados 1 y 2** después de hablar con el cliente.

## La ficha, resuelta con Patitas

### 5W2H

| Pregunta | Lo que sabemos | Hueco |
|---|---|---|
| Qué | Apuntarse y borrarse de turnos; cuadrante de la coordinadora | — |
| Por qué | Hoy se pierden las bajas de última hora entre mensajes | — |
| Quién | Unas cuarenta personas voluntarias y una coordinadora | ¿Hay más de una persona que coordine? |
| Cuándo | Turnos de paseo y limpieza, mañana y tarde | ¿Cuántas plazas por turno? ¿Cambian? |
| Dónde | Se apuntan desde casa; el cuadrante se mira en el refugio | ¿Hay cobertura en el refugio? |
| Cómo | Desde el móvil | ¿Qué dispositivo usa la coordinadora? |
| Cuánto | Poco presupuesto | ¿Tienen ya alojamiento web? |

### Guion de entrevista (extracto)

| Nº | Tema | Pregunta (abierta) | Qué decisión depende de la respuesta |
|---|---|---|---|
| 1 | Proceso actual | ¿Cómo os organizáis hoy cuando alguien no puede ir a su turno? | Si el aviso de bajas es Must o Should |
| 2 | Volumen | ¿Cuántas personas caben en cada turno y de qué depende? | Modelo de datos: plazas fijas o por turno |
| 3 | Lugar y dispositivos | ¿Desde dónde y con qué miráis el cuadrante cada mañana? | Tipo de aplicación y pantalla del cuadrante |

### Acta (extracto)

| Pregunta | Respuesta del cliente | Qué cambia en nuestro diseño |
|---|---|---|
| ¿Cómo os organizáis cuando alguien no puede ir? | «Me escriben, a veces a las siete de la mañana, y no siempre lo veo» | El aviso de bajas de última hora pasa a ser importante (Should, con fecha) |
| ¿Cuántas personas caben en cada turno? | «Depende: paseo de mañana, cuatro; limpieza, dos» | Las plazas son un dato de cada turno, no un número fijo |
| ¿Desde dónde miráis el cuadrante? | «Lo consulto ya en el refugio, en el móvil» | El cuadrante se diseña para móvil |
| Pendiente | «Lo del alojamiento lo pregunto» | Hipótesis en el apartado 3 |

### Apartado 3: hipótesis

| Hipótesis | De dónde sale | Qué decisión depende de ella |
|---|---|---|
| La protectora tiene un alojamiento web con PHP y MySQL | Lo dijo de pasada; está pendiente de confirmar | Stack (apartado 6) y presupuesto (13) |
| En el refugio hay cobertura móvil suficiente para cargar el cuadrante | Suposición del equipo | Viabilidad (9) y maquetas (11) |
| No hay voluntarios menores de edad | Suposición del equipo | Protección de datos (8 y 10) |

## Plantilla para vuestro trabajo

**5W2H**

| Pregunta | Lo que sabemos | Hueco |
|---|---|---|
| Qué | | |
| Por qué | | |
| Quién | | |
| Cuándo | | |
| Dónde | | |
| Cómo | | |
| Cuánto | | |

**Guion de entrevista**

| Nº | Tema | Pregunta (abierta) | Qué decisión depende de la respuesta |
|---|---|---|---|
| 1 | | | |

**Acta**

| Pregunta | Respuesta del cliente | Qué cambia en nuestro diseño |
|---|---|---|
| | | |

**Apartado 3: hipótesis**

| Hipótesis | De dónde sale | Qué decisión depende de ella |
|---|---|---|
| | | |
