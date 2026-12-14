# 0616 · Proyecto Intermodular (DAW)

## Fase 1 · 1. Las empresas del sector y quién haría vuestro proyecto

Contexto · RA1.a · RA1.b · RA1.c · 2º DAW

*Antes de diseñar una aplicación conviene saber en qué mundo se movería: qué empresas hacen cosas parecidas, de qué tamaño son, cómo ganan dinero y cómo se organizan por dentro. Esta página da las herramientas para clasificar una empresa del sector y para comparar vuestro proyecto con lo que ya existe. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora de animales que recorre toda esta guía.*

## 1. Por qué empezar por el sector

Vuestro proyecto lo podría construir y vender una empresa real. Pensar en esa empresa obliga a responder preguntas que, si no, nadie se hace: ¿quién más hace esto?, ¿lo hace mejor?, ¿quién pagaría por ello?, ¿cuánta gente haría falta? Todo lo que salga aquí vuelve a aparecer más adelante, cuando decidáis el alcance, el presupuesto o la financiación.

## 2. Cómo se clasifica una empresa

### La actividad: la CNAE

La **CNAE** (Clasificación Nacional de Actividades Económicas) es el sistema oficial para clasificar a qué se dedica una empresa. Quien se da de alta como empresa o autónomo declara una o varias actividades con su código. Sirve para estadísticas, para impuestos y para que cualquiera sepa a qué se dedica una empresa.

Desde 2025 está en vigor la **CNAE-2025** (Real Decreto 10/2025), que sustituye a la CNAE-2009. Las actividades que más os interesan están en la nueva sección K:

| Código | Actividad |
|---|---|
| 62.10 | Actividades de programación informática |
| 62.20 | Actividades de consultoría informática y gestión de instalaciones informáticas |
| 62.90 | Otros servicios relacionados con las tecnologías de la información y la informática |
| 63.10 | Infraestructura informática, tratamiento de datos, hosting y actividades relacionadas |

Si en una web encontráis códigos como 62.01 o 62.02, son de la CNAE-2009: buscad su equivalencia en la clasificación nueva antes de usarlos. La estructura completa está en la web del INE.

### El tamaño

El criterio más estable para trabajar es el número de personas empleadas:

| Tamaño | Personas empleadas |
|---|---|
| Microempresa | menos de 10 |
| Pequeña | menos de 50 |
| Mediana | menos de 250 |
| Grande | 250 o más |

Existe también un criterio económico (facturación y balance) fijado por la Unión Europea. Si lo usáis, consultad los umbrales vigentes en la fuente oficial. La mayoría de empresas del sector TIC en España son microempresas o autónomos, aunque las más visibles sean las grandes.

### El modelo de negocio

- **Producto:** se construye una vez y se vende o se alquila muchas veces (una aplicación, un servicio por suscripción).
- **Servicio:** se cobra por el trabajo o el tiempo dedicado (desarrollo a medida, consultoría).
- **B2B:** el cliente es otra empresa u organización.
- **B2C:** el cliente es la persona final.

No son excluyentes: una empresa puede vender un producto a organizaciones (producto + B2B) y además ofrecer desarrollo a medida (servicio).

## 3. Cómo se organiza una empresa por dentro

Los departamentos habituales de una empresa de software son dirección, desarrollo, calidad (QA), sistemas o DevOps, producto y diseño (UX/UI), comercial, marketing y administración y recursos humanos.

En una microempresa no hay departamentos: una misma persona cubre varias funciones y casi todo el peso está en desarrollo y producto. En una empresa grande cada bloque tiene varios equipos dentro, y comercial y recursos humanos crecen con los clientes y la plantilla. Al pensar en quién haría vuestro proyecto, pensad en funciones, no en un organigrama de cartón: ¿quién programa?, ¿quién habla con el cliente?, ¿quién prueba?

## 4. Comparar vuestro proyecto con lo que ya existe

La comparación se hace con **dos empresas o proyectos reales** que hagan algo parecido, punto por punto: qué ofrecen, qué necesidad cubren, para quién, qué recursos usan y qué se puede aprender de ellos. Y siempre con fuente.

Dos reglas:

- **Si no encontráis un dato con seguridad, escribid «no verificado».** Un dato inventado que suena bien es peor que un hueco reconocido.
- **Una IA puede orientar, pero no es una fuente.** El dato tiene que estar en una web que podáis abrir y citar.

## 5. Errores comunes

- **Usar códigos de la CNAE antigua** sin comprobar su equivalencia.
- **Comparar con gigantes.** Una multinacional no os dice nada de cómo trabajaría un equipo de tres personas. Buscad referentes de un tamaño parecido al vuestro.
- **Clasificar «a ojo».** Cada clasificación necesita su motivo: por qué es producto y no servicio, por qué B2B.
- **Fuentes que no se pueden abrir** o que son la respuesta de una IA.

## La ficha, resuelta con Patitas

Patitas la desarrollaría un equipo pequeño que vende la aplicación a protectoras y asociaciones. Los referentes reales no se nombran aquí: en vuestra ficha van con su nombre y su fuente.

| Elemento | Patitas | Referente 1 | Referente 2 | Conclusiones |
|---|---|---|---|---|
| Clasificación | 62.10 · microempresa · producto + B2B | Una aplicación genérica de gestión de voluntariado: 62.10 · pequeña · producto por suscripción, B2B | Una empresa que hace webs a medida para asociaciones: 62.10 · micro · servicio, B2B | Patitas se parece más al referente 1, pero con un tamaño como el del 2 |
| Producto o servicio | Turnos de paseo y limpieza: apuntarse, borrarse y el cuadrante de la coordinadora | Gestión completa de voluntariado: fichas, formación, horas | Webs con formulario de contacto y donaciones | El referente 1 hace mucho más; Patitas solo hace bien una cosa |
| Necesidad que cubre | Saber con quién se cuenta cada día sin perseguir a nadie por mensajes | Organizar programas de voluntariado grandes | Dar visibilidad a la asociación | La necesidad es real: hoy se resuelve con una hoja compartida y mensajes |
| Destinatarios | Protectoras pequeñas, sus voluntarios y su coordinadora | ONG medianas y grandes | Cualquier asociación | Patitas apunta a un hueco: organizaciones demasiado pequeñas para el referente 1 |
| ODS vinculado | ODS 15 (vida de ecosistemas terrestres), de forma indirecta | No verificado | No verificado | Relación débil: no conviene forzarla |
| Recursos necesarios | Un equipo de 2-3 personas, alojamiento web sencillo | No verificado | No verificado | Realista con lo que hay en el ciclo |
| Posibles mejoras | Aviso de bajas de última hora | Tiene recordatorios automáticos | — | Los recordatorios son un buen Should para Patitas |
| Fuentes | — | (web oficial y fecha de consulta) | (web oficial y fecha de consulta) | — |

Fijaos en los «no verificado»: no se rellenan con lo que parece probable.

## Plantilla para vuestro trabajo

| Elemento | Nuestro proyecto | Referente 1 | Referente 2 | Conclusiones |
|---|---|---|---|---|
| Clasificación (CNAE, tamaño, modelo de negocio) | | | | ¿Encaja la de los referentes con la nuestra? |
| Producto o servicio | | | | ¿En qué se parecen y en qué se diferencian? |
| Necesidad que cubre | | | | ¿Es una necesidad real? |
| Destinatarios | | | | ¿Está bien enfocado? |
| ODS vinculado | | | | ¿Coincide el enfoque? |
| Recursos necesarios | | | | ¿Es realista con lo que tenemos? |
| Posibles mejoras | | | | ¿Qué podemos aprender de ellos? |
| Fuentes (enlace y fecha de consulta, o «no verificado») | — | | | ¿Se pueden contrastar? |
