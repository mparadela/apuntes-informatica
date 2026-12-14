# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 8. Fases, recursos y presupuesto

Diseño · Apartado 13 de la propuesta técnica · RA2.c · RA2.e · RA2.f · 2º DAW

*Cuánto costaría construir la aplicación: el desarrollo dividido en fases con entrega, los recursos humanos y materiales de cada una y el presupuesto, con sus cuentas y sus fuentes. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora. Todas las cifras de esta página son inventadas.*

## 1. Fases: bloques con entrega

Una **fase** es un bloque de trabajo que termina en algo que se puede enseñar, con un orden. No son las fases del módulo: son las de vuestro desarrollo. Aquí van fases grandes y horas totales; el detalle por tareas llega en la Fase 3.

De cada fase, cuatro cosas:

1. **Qué entrega:** algo que se puede enseñar, no una actividad suelta.
2. **Cuántas horas** lleva de verdad, de todo el equipo. El total tiene que caber en el tiempo que tenéis.
3. **Quién la hace:** el perfil, no el nombre, porque es lo que lleva el precio.
4. **Qué necesita antes:** otras fases, dispositivos, un servidor, datos de prueba.

Si una pieza de la arquitectura no aparece en ninguna fase, nadie la va a construir.

## 2. Recursos

- **Humanos:** qué perfil y cuántas horas.
- **Materiales:** aparatos, programas, servicios, alojamiento, dominio.

De cada uno: cuánto, en qué fase y quién lo pone (el equipo, el cliente o hay que comprarlo). Lo que ya existe también se escribe, con coste cero y la hipótesis detrás. Pensad en lo que se olvida: datos de prueba, tiempo de pruebas, copias de seguridad, documentación para quien lo use y quien lo mantenga.

## 3. Del recurso al presupuesto

1. **Horas × coste por hora** de cada perfil. El coste por hora de una persona contratada se calcula como (salario bruto anual + cotización de la empresa a la Seguridad Social) ÷ horas de trabajo efectivas al año. El salario sale de las tablas de un convenio del sector y la cotización, de la normativa vigente.
2. **Materiales y servicios:** cantidad × precio.
3. **Imprevistos:** un porcentaje que se decide y se justifica, aparte, no escondido en las horas.
4. **Fuente y fecha** de cada precio. Sin fuente, es una hipótesis y se marca como tal.

Es **coste, no precio:** no lleva margen de beneficio ni IVA. Si añadís un margen, va en una línea aparte y con su motivo. Y aquí no se decide quién lo paga: eso es la financiación.

## 4. Errores comunes

- **Fases que son actividades** («programar», «documentar») sin nada que enseñar.
- **Horas que no caben** en el tiempo que tenéis.
- **Precios sin fuente** o con una fuente que no se puede abrir.
- **Solo el resultado,** sin las cuentas.
- **Olvidar lo que pone el cliente** o lo que ya existe.

## La ficha, resuelta con Patitas

### 13.1 Fases del desarrollo

| Fase | Qué se hace y qué se entrega | Horas (equipo) | Perfil | Antes tiene que estar |
|---|---|---|---|---|
| 1 · Prototipo | Maquetas navegables de las cuatro pantallas, revisadas con la coordinadora | 8 | Desarrollo web | Maquetas (apartado 11) |
| 2 · Datos y lógica | Base de datos y reglas de plazas y bajas funcionando con datos ficticios | 24 | Desarrollo web | Fase 1 · acceso al alojamiento |
| 3 · Pantallas | Las cuatro pantallas conectadas a la lógica | 24 | Desarrollo web | Fase 2 |
| 4 · Pruebas | Criterios de aceptación y no funcionales comprobados | 12 | Desarrollo web | Fase 3 |
| 5 · Puesta en marcha | Aplicación publicada y coordinadora formada | 4 | Desarrollo web | Fase 4 |
| | **Total** | **72** | | |

### 13.2 Recursos

| Recurso | Humano o material | Fases | Cuánto | Quién lo pone |
|---|---|---|---|---|
| Desarrollo web | Humano | 1-5 | 72 h | La empresa |
| Alojamiento con PHP y MySQL | Material | 2-5 | El que ya tiene la protectora | El cliente (hipótesis: apartado 3) |
| Dominio | Material | 5 | El de la web de la protectora | El cliente (hipótesis) |
| Móviles de prueba | Material | 4 | Uno Android y uno iPhone | El equipo |
| Datos de prueba | Material | 2-4 | 20 voluntarios y dos semanas de turnos inventados | El equipo (dentro de la fase 2) |

### 13.3 Presupuesto (cifras inventadas)

| Concepto | Cuenta | Total | Fuente | De qué recurso sale |
|---|---|---|---|---|
| Desarrollo web | 72 h × 20 €/h | 1.440 € | Inventada; en un proyecto real, tabla del convenio con enlace y fecha | Desarrollo web |
| Alojamiento y dominio | Ya existen | 0 € | Hipótesis: lo confirma el cliente | Alojamiento, dominio |
| Móviles de prueba | Los del equipo | 0 € | — | Móviles |
| Imprevistos | 15 % de 1.440 € | 216 € | Decisión del equipo: hay dos ámbar en la viabilidad | — |
| **Total** | | **1.656 €** | | |

### 13.4 Lo que no está y lo que puede cambiarlo

| Partida o supuesto | Por qué no está o en qué se apoya | De quién depende | ¿Pregunta para el cliente? |
|---|---|---|---|
| Alojamiento | Suponemos que el actual sirve | De la protectora | Sí |
| Mantenimiento tras la puesta en marcha | Fuera del alcance de esta versión | De un acuerdo aparte | Sí |
| Margen de beneficio e IVA | Es coste, no precio | — | No |

## Plantilla para vuestro trabajo

**13.1 Fases del desarrollo**

| Fase | Qué se hace y qué se entrega | Horas (equipo) | Perfil | Antes tiene que estar |
|---|---|---|---|---|
| | | | | |
| | **Total** | | | |

**13.2 Recursos humanos y materiales**

| Recurso | Humano o material | Fases | Cuánto y cuánto tiempo | Quién lo pone |
|---|---|---|---|---|
| | | | | |

**13.3 Presupuesto**

| Concepto | Cantidad × precio unitario | Total (€) | Fuente (enlace y fecha) o «hipótesis» | De qué recurso sale |
|---|---|---|---|---|
| | | | | |
| Imprevistos (% y por qué) | | | | |
| **Total** | | | | |

**13.4 Lo que no está en el presupuesto y lo que puede cambiarlo**

| Partida o supuesto | Por qué no está o en qué se apoya | Quién lo asume o de quién depende | ¿Pregunta para el cliente? |
|---|---|---|---|
| | | | |
