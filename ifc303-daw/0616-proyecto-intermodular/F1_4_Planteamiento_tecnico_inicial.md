# 0616 · Proyecto Intermodular (DAW)

## Fase 1 · 4. El planteamiento técnico inicial

Contexto → diseño · RA1.i · 2º DAW

*Con el contexto claro, toca una primera idea de cómo resolver el problema. No es el diseño definitivo: es el punto de partida, con lo que sabéis y lo que no, que en la Fase 2 crecerá hasta ser la propuesta técnica. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. Mismo problema, distinta solución

Un mismo problema admite muchas soluciones. Hay cosas que vienen dadas (el cliente, lo que necesita, los datos de partida, la norma de trabajar siempre con datos ficticios) y cosas que decide cada equipo: las tecnologías, el tipo de aplicación, qué entra en la primera versión y cómo os organizáis. Lo que decidís vosotros se justifica por escrito.

## 2. Los seis apartados

1. **Usuario objetivo.** Quién usa la aplicación en el día a día y en qué momento. Un perfil concreto, no «todo el mundo».
2. **Alcance preliminar (MoSCoW).** Qué entra y qué no en una primera versión: *Must* (imprescindible), *Should* (importante pero no vital), *Could* (si sobra tiempo) y *Won't* (no en esta versión, y se dice).
3. **Preguntas para el cliente.** Lo que no sabéis y necesitáis saber antes de construir. Mínimo tres, escritas como preguntas.
4. **Origen de los datos.** De dónde salen los datos, cómo llegan a la aplicación y cómo se mantienen al día.
5. **Tipo de aplicación.** Web adaptada al móvil, aplicación web instalable, híbrida o nativa, y por qué.
6. **Stack.** Con qué tecnologías lo haríais. Primera idea, sujeta a cambios.

## 3. Hipótesis: lo que todavía no sabéis

Es normal no tenerlo todo claro. Lo que no está bien es rellenar un hueco con un dato inventado. Si algo no lo sabéis, escribid vuestra mejor hipótesis y marcadla como **«a confirmar»**. Esas hipótesis son justo las que se convierten en preguntas para el cliente.

## 4. Errores comunes

- **Un MoSCoW en el que todo es Must.** Si todo es imprescindible, no habéis decidido nada.
- **Olvidar el Won't.** Decir lo que no se va a hacer evita malentendidos con el cliente.
- **Elegir la tecnología antes de saber qué hay que hacer.**
- **Preguntas que ya responde el enunciado,** o que piden al cliente que elija la tecnología.

## La ficha, resuelta con Patitas

| Apartado | Patitas |
|---|---|
| 1. Usuario objetivo | Las personas voluntarias, que se apuntan desde su móvil, normalmente por la tarde y desde casa; y la coordinadora, que consulta el cuadrante en el refugio cada mañana |
| 2. Alcance (MoSCoW) | **Must:** ver turnos libres, apuntarse, borrarse, cuadrante de la coordinadora, acceso con usuario. **Should:** aviso a la coordinadora de las bajas de última hora. **Could:** historial de turnos de cada persona. **Won't:** adopciones, donaciones, fichas de los animales |
| 3. Preguntas para el cliente | ¿Cuántas plazas tiene cada turno y cambian según el día? · ¿Qué pasa hoy cuando alguien no se presenta? · ¿Desde dónde y con qué dispositivo mira la coordinadora el cuadrante? · ¿Hay voluntarios menores de edad? |
| 4. Origen de los datos | La coordinadora da de alta a cada voluntario y crea los turnos en la propia aplicación. La lista actual de la hoja de cálculo se podría importar una vez (a confirmar) |
| 5. Tipo de aplicación | Web adaptada al móvil: no hay que instalar nada ni publicar en tiendas, y vale para cualquier móvil |
| 6. Stack | PHP y MySQL, que el equipo ya ha usado, en el alojamiento web que tiene la protectora (a confirmar que lo permite) |

## Plantilla para vuestro trabajo

| Apartado | Vuestro planteamiento |
|---|---|
| 1. Usuario objetivo: quién y en qué momento | |
| 2. Alcance (Must, Should, Could, Won't) | |
| 3. Preguntas para el cliente (mínimo tres) | |
| 4. Origen de los datos | |
| 5. Tipo de aplicación y por qué | |
| 6. Stack (primera idea) | |
