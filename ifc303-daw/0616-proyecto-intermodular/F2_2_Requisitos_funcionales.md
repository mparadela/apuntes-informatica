# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 2. Requisitos funcionales

Diseño · Apartado 7 de la propuesta técnica · RA2.h · RA2.d · 2º DAW

*Un requisito es algo que la aplicación tiene que hacer o cumplir para que el cliente la dé por buena. Esta página explica cómo se escriben los requisitos funcionales para que se puedan comprobar. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. Funcionales y no funcionales

- **Funcional (RF):** qué hace la aplicación. «Apuntarse a un turno», «ver el cuadrante del día».
- **No funcional (RNF):** cómo de bien lo hace y en qué condiciones. «Funciona en cualquier móvil», «nadie sin cuenta ve datos». Se trabajan en la página siguiente.

## 2. Cómo se escribe un requisito funcional

> **RF-XX · El sistema debe permitir [a quién] [qué] [en qué condición]**

- **Uno por frase.** Si lleva «y», probablemente son dos.
- **Se puede comprobar el día de la demo.** Alguien puede hacerlo delante del cliente y ver si funciona.
- **Dice qué, no cómo.** Nada de tecnologías ni de botones.
- **Tiene origen:** el enunciado, el cliente o el equipo.
- **Tiene prioridad:** la de vuestro MoSCoW.

| ✗ Así no | ✓ Así sí |
|---|---|
| «Gestionar los turnos de forma eficiente con una base de datos MySQL» | RF-02 · El sistema debe permitir a una persona voluntaria apuntarse a un turno que tenga plazas libres |
| «La coordinadora puede ver y modificar todo» | RF-04 · El sistema debe permitir a la coordinadora ver, para un día concreto, quién está apuntado a cada turno |

## 3. De dónde salen

Del alcance (los Must primero), de las respuestas del cliente y de lo que descubrís al escribir: muchas veces un requisito pide otro que nadie había dicho. Si para apuntarse hay que saber quién eres, hace falta un requisito de acceso; si la coordinadora tiene que ver turnos, alguien tiene que crearlos.

## 4. Errores comunes

- **Requisitos que son tareas** («crear la base de datos»): eso es cómo se construye, no qué hace.
- **Requisitos que no se pueden comprobar:** «que sea fácil de usar» (eso, si acaso, es un no funcional con cifra).
- **Dos requisitos en uno.**
- **Olvidar los de administración:** quién da de alta a la gente, quién crea los turnos.

## La ficha, resuelta con Patitas

| Código | Requisito | Origen | Prioridad |
|---|---|---|---|
| RF-01 | El sistema debe permitir a una persona voluntaria ver los turnos con plazas libres de las dos próximas semanas | Cliente | Must |
| RF-02 | El sistema debe permitir a una persona voluntaria apuntarse a un turno que tenga plazas libres | Cliente | Must |
| RF-03 | El sistema debe permitir a una persona voluntaria borrarse de un turno en el que está apuntada | Cliente | Must |
| RF-04 | El sistema debe permitir a la coordinadora ver, para un día concreto, quién está apuntado a cada turno | Cliente | Must |
| RF-05 | El sistema debe permitir a la coordinadora crear turnos indicando tipo, fecha, franja y número de plazas | Equipo | Must |
| RF-06 | El sistema debe permitir a la coordinadora dar de alta y de baja a personas voluntarias | Equipo | Must |
| RF-07 | El sistema debe permitir entrar solo a personas dadas de alta, con su usuario y contraseña | Equipo | Must |
| RF-08 | El sistema debe avisar por correo a la coordinadora cuando alguien se borra de un turno con menos de 24 horas de antelación | Cliente | Should |
| RF-09 | El sistema debe permitir a una persona voluntaria ver los turnos a los que ha ido | Equipo | Could |

RF-05, RF-06 y RF-07 no los pidió nadie: salieron al preguntarse quién crea los turnos y cómo sabe la aplicación quién eres.

## Plantilla para vuestro trabajo

| Código | Requisito («El sistema debe permitir…») | Origen (enunciado, cliente, equipo) | Prioridad (MoSCoW) |
|---|---|---|---|
| RF-01 | | | |
| RF-02 | | | |
