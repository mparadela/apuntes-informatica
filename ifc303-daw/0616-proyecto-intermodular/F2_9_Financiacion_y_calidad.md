# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 9. Financiación y calidad

Diseño · Apartados 14 y 15 de la propuesta técnica · RA2.g · RA2.i · 2º DAW

*De dónde saldría el dinero para hacer el proyecto si lo hiciera una empresa, y cómo se controla que la aplicación hace bien lo que promete. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora. Las cifras y las ayudas de esta página son inventadas.*

## 1. Financiación: del total a quién lo paga

Se parte del total del presupuesto. No todo hay que pagarlo antes de cobrar, así que la primera pregunta es: **¿cuánto hay que tener pagado antes de ingresar nada?** Después, quién lo pone y a cambio de qué.

| Opción | Qué es |
|---|---|
| Recursos propios | Lo pone la empresa o sus socios. No se devuelve |
| Ayuda pública (subvención) | No se devuelve, pero se justifica en qué se gasta y tiene plazo |
| Préstamo | Se devuelve, con intereses |
| Otras | Por ejemplo, un cliente que paga una parte por adelantado |

## 2. Vigente, con fuente y fecha

Cada opción lleva: su nombre y quién la ofrece, cuánto cubriría y con qué condiciones (si se devuelve, qué se exige, qué plazo), el enlace y la fecha de consulta y si sigue abierta hoy. Las ayudas abren y cierran: una que ya no existe no sirve, aunque salga la primera en un buscador. Si usáis IA para buscar, abrid el enlace antes de apuntar nada.

La elección se justifica frente a las alternativas: qué ventaja tiene y qué riesgo asumís.

## 3. Calidad: qué se controla, cómo y cuándo

Un plan de calidad dice **qué** aspecto concreto se controla, **de dónde sale** (una historia con su criterio, un no funcional), **cómo se comprueba** (con qué prueba y con qué datos ficticios) y **cuándo** (en qué fase).

- ✗ «Que funcione bien»: no se puede comprobar.
- ✓ «Nadie se apunta a un turno completo»: se prueba intentándolo desde dos móviles a la vez.

Y también lo que **no** vais a poder comprobar, por qué y qué riesgo supone. Escribirlo vale más que callarlo.

## 4. Errores comunes

- **Ayudas caducadas** o sin fuente.
- **Confundir subvención y préstamo.**
- **Elegir sin comparar.**
- **Aspectos de calidad genéricos** que no salen de ninguna historia ni de ningún no funcional.
- **Pruebas sin momento:** si no está en ninguna fase, no se hará.

## La ficha, resuelta con Patitas

Una empresa pequeña desarrolla Patitas para la protectora. Cifras y ayudas inventadas.

### 14.1 Cuánto hay que financiar

| Partida | Importe | ¿Cuándo hay que pagarla? |
|---|---|---|
| Horas de desarrollo | 1.440 € | Durante el desarrollo, antes de cobrar |
| Imprevistos | 216 € | Durante el desarrollo |
| **Total antes de ingresar** | **1.656 €** | |

### 14.2 Opciones

| Opción | Qué cubriría y con qué condiciones | Fuente y fecha | ¿Abierta hoy? |
|---|---|---|---|
| Anticipo del cliente | El 30 % al firmar (497 €). No se devuelve si se entrega lo acordado | Contrato con la protectora | — |
| Recursos propios | El resto (1.159 €). No se devuelve; lo ponen las socias | — | — |
| Ayuda pública «de ejemplo» para empresas nuevas | Hasta 3.000 €. Se justifica el gasto; hay plazo de solicitud | Enlace y fecha (en este ejemplo, ficticios) | Comprobar |
| Préstamo «de ejemplo» | 2.000 €. Se devuelve con intereses | Web de la entidad y fecha | Comprobar |

### 14.3 Elección

Anticipo del cliente y recursos propios: cubren el total sin deuda y sin depender de un plazo de concesión. La ayuda se pide si está abierta, para el siguiente cliente. El préstamo queda como plan B: la cantidad es pequeña y no compensa pagar intereses. El riesgo que asumimos: si la protectora no paga el anticipo, el proyecto se retrasa.

### 15.1 Calidad

| Aspecto | De dónde sale | Cómo se comprueba | Cuándo |
|---|---|---|---|
| Nadie se apunta a un turno completo | HU-01, CA2 | Apuntarse a la última plaza desde dos móviles a la vez: el segundo ve el aviso | Fase 2 · Datos y lógica |
| Sin sesión no se ve nada | RNF-01 | Abrir cada dirección sin entrar: siempre lleva al acceso | Fase 4 · Pruebas |
| Las voluntarias no ven teléfonos | RNF-02 | Entrar como voluntaria y revisar todas las pantallas | Fase 4 · Pruebas |
| La lista carga rápido en el refugio | RNF-05 | Medir con la red limitada y con 20 voluntarios y dos semanas de turnos ficticios | Fase 4 · Pruebas |
| La coordinadora se entera de las bajas | HU-03, CA2 | Borrarse con menos de 24 h y comprobar el correo y el aviso del cuadrante | Fase 4 · Pruebas |

### 15.2 Lo que no vamos a poder comprobar

| Lo que no se comprueba | Por qué | Qué riesgo supone |
|---|---|---|
| Uso con cuarenta personas reales a la vez | No las tenemos; solo datos ficticios | Algún problema de rendimiento que no veamos hasta el uso real |
| Todos los modelos de móvil | Solo tenemos dos | Que algo se vea mal en un móvil antiguo |

## Plantilla para vuestro trabajo

**14.1 Cuánto hay que financiar**

| Partida (del apartado 13) | Importe (€) | ¿Cuándo hay que pagarla? |
|---|---|---|
| | | |
| **Total antes de ingresar** | | |

**14.2 Opciones**

| Opción | Qué cubriría y con qué condiciones | Fuente (enlace) y fecha de consulta | ¿Sigue abierta hoy? |
|---|---|---|---|
| | | | |

**14.3 Elección y razones,** frente a las alternativas: ventaja y riesgo.

**15.1 Calidad**

| Aspecto que se controla | De dónde sale (historia, criterio o RNF) | Cómo se comprueba (qué prueba, con qué datos ficticios) | Cuándo (fase) |
|---|---|---|---|
| | | | |

**15.2 Lo que no vais a poder comprobar**

| Lo que no se comprueba | Por qué | Qué riesgo supone |
|---|---|---|
| | | |
