# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 3. Historias de usuario y requisitos no funcionales

Diseño · Apartado 8 de la propuesta técnica · RA2.h · 2º DAW

*Un requisito dice qué hace la aplicación. Una historia de usuario cuenta lo mismo desde quien la usa, y sus criterios de aceptación dicen cuándo está terminada. Los requisitos no funcionales dicen cómo de bien tiene que hacerlo. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. La historia de usuario

> **Como** [quién, con nombre de rol], **quiero** [qué quiere hacer], **para** [qué consigue con ello].

El «para» es la pieza que más se olvida y la más útil. Si no sabéis escribirlo, quizá ese requisito no hace falta. Y a veces el «para» descubre un requisito que no estaba.

| ✗ Así no | ✓ Así sí |
|---|---|
| Como usuario, quiero gestionar los turnos. | Como voluntaria, quiero apuntarme a un turno de paseo con plazas libres, para que la coordinadora sepa con quién cuenta ese día. |

¿Quién es «usuario»? ¿Qué es «gestionar»? ¿Para qué?

## 2. Los criterios de aceptación

Son las condiciones para que el cliente diga «esto está terminado»:

> **Dado** [la situación de partida], **cuando** [lo que hace la persona], **entonces** [lo que tiene que pasar, y se ve].

- Al menos **un caso normal y uno en que algo va mal.**
- El «entonces» se ve en la pantalla o en los datos: nada de «funciona bien».
- El día de la demo, el cliente los prueba uno a uno.

## 3. Hace lo que pide… y aun así no vale

Una aplicación que cumple todos los requisitos funcionales puede ser rechazada si tarda diez segundos en cargar, si se cuelga cuando la usan varias personas a la vez o si cualquiera puede ver los teléfonos de los demás. Eso son **requisitos no funcionales**: cómo de bien lo hace y en qué condiciones. El cliente casi nunca los dice, porque los da por hechos.

Seis categorías que pesan en casi cualquier proyecto web:

| Categoría | La pregunta |
|---|---|
| Seguridad | Quién entra y qué ve cada uno |
| Protección de datos | Qué datos personales se guardan, solo los necesarios, y cuándo se borran |
| Accesibilidad | ¿La puede usar todo el mundo? Contraste, tamaño, avisos que no dependen solo del color |
| Compatibilidad | ¿Funciona en los dispositivos que de verdad se usan? |
| Rendimiento | ¿Es rápida en las condiciones reales? |
| Usabilidad | ¿La usa sin ayuda quien no es técnico? |

Las obligaciones legales también se escriben como requisitos comprobables. Si la aplicación guarda datos personales, se aplican el RGPD y la Ley Orgánica 3/2018: solo los datos que hacen falta, cada uno ve solo lo suyo y se borran cuando dejan de hacer falta.

## 4. Cómo se escribe un no funcional

> **RNF-XX · categoría · condición con cifra o con una comprobación concreta · origen**

| ✗ Así no | ✓ Así sí |
|---|---|
| La aplicación será segura. | Seguridad · Solo entran personas dadas de alta con su propia cuenta; sin sesión no se ve ningún dato. (cliente + equipo) |
| La aplicación es rápida. | Rendimiento · La lista de turnos se ve en menos de 3 s con una conexión móvil lenta. (3 s: equipo) |

Si la cifra no la ha dado el cliente, la propone el equipo y se indica en el origen.

## 5. Errores comunes

- **Historias sin «para».**
- **Criterios que no se ven:** «entonces funciona correctamente».
- **Solo el caso feliz.** Lo que va mal es lo que más tareas genera después.
- **No funcionales sin cifra ni comprobación.**
- **Datos reales en los ejemplos.** Siempre inventados.

## La ficha, resuelta con Patitas

### 8.1 Historias de usuario

**HU-01 · Voluntaria que se apunta** (RF-01, RF-02)

| | |
|---|---|
| Historia | Como voluntaria, quiero apuntarme a un turno de paseo con plazas libres, para que la coordinadora sepa con quién cuenta ese día |
| CA1 · caso normal | Dado un turno con plazas libres, cuando la voluntaria pulsa «Apuntarme», entonces el turno aparece en «Mis turnos» y le queda una plaza menos |
| CA2 · algo va mal | Dado un turno completo, cuando alguien intenta apuntarse, entonces ve «Este turno ya está completo» y no se guarda nada |
| CA3 · algo va mal | Dado un turno al que la voluntaria ya está apuntada, cuando intenta apuntarse otra vez, entonces ve «Ya estás en este turno» |

**HU-02 · Coordinadora que mira el cuadrante** (RF-04)

| | |
|---|---|
| Historia | Como coordinadora, quiero ver quién va a cada turno del día, para saber con quién cuento y a quién llamar si falta gente |
| CA1 · caso normal | Dado un día con turnos, cuando la coordinadora abre el cuadrante, entonces ve cada turno con los nombres apuntados y las plazas libres |
| CA2 · algo va mal | Dado un turno con alguien que se ha borrado en las últimas 24 h, cuando abre el cuadrante, entonces ese turno aparece marcado con un aviso y el número de plazas que faltan |

**HU-03 · Voluntaria que no puede ir** (RF-03, RF-08)

| | |
|---|---|
| Historia | Como voluntaria, quiero borrarme de un turno al que no puedo ir, para que la plaza quede libre para otra persona |
| CA1 · caso normal | Dado un turno en el que estoy apuntada, cuando pulso «No puedo ir» y lo confirmo, entonces el turno desaparece de «Mis turnos» y la plaza vuelve a estar libre |
| CA2 · algo va mal | Dado un turno que empieza en menos de 24 h, cuando me borro, entonces se me pide confirmación y la coordinadora recibe un aviso |

### 8.2 Requisitos no funcionales

| Código | Categoría | Requisito | Cómo se comprueba | Origen |
|---|---|---|---|---|
| RNF-01 | Seguridad | Solo entran personas dadas de alta con su cuenta; sin sesión no se ve ningún dato | Abrir cualquier dirección de la aplicación sin sesión: redirige al acceso | Cliente + equipo |
| RNF-02 | Protección de datos | De cada voluntaria solo se guardan nombre, teléfono y correo; los teléfonos solo los ve la coordinadora | Revisar el modelo de datos y entrar como voluntaria: no ve teléfonos de nadie | Equipo (RGPD) |
| RNF-03 | Accesibilidad | Texto de al menos 16 px, contraste suficiente y estados que no se indican solo con color | Revisión con una herramienta de contraste y en escala de grises | Equipo |
| RNF-04 | Compatibilidad | Funciona en el navegador actual de móviles Android e iOS | Probar en un móvil de cada tipo | Cliente |
| RNF-05 | Rendimiento | La lista de turnos se ve en menos de 3 s con una conexión móvil lenta | Medir con la red limitada desde las herramientas del navegador | Equipo |
| RNF-06 | Usabilidad | Una persona nueva se apunta a un turno sin ayuda en menos de un minuto | Pedírselo a alguien que no la haya visto nunca | Equipo |

## Plantilla para vuestro trabajo

**8.1 Historias de usuario** (copiad una tabla por historia)

**HU-01 · [rol]** (RF-__)

| | |
|---|---|
| Historia | Como …, quiero …, para … |
| CA1 · caso normal | Dado …, cuando …, entonces … |
| CA2 · algo va mal | Dado …, cuando …, entonces … |

**8.2 Requisitos no funcionales**

| Código | Categoría | Requisito (con cifra o condición) | Cómo se comprueba | Origen |
|---|---|---|---|---|
| RNF-01 | Seguridad | | | |
| RNF-02 | Protección de datos | | | |
| RNF-03 | Accesibilidad | | | |
| RNF-04 | Compatibilidad | | | |
| RNF-05 | Rendimiento | | | |
| RNF-06 | Usabilidad | | | |
