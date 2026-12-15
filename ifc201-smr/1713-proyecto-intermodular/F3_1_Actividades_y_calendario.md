# 1713 · Proyecto Intermodular (SMR)

## Fase 3 · 1. Las actividades y su calendario

La planificación · Apartado 1 del plan de ejecución · RA3.a · 2º SMR

*En la Fase 2 decidisteis qué se va a hacer. En la Fase 3 decidís cómo, quién, cuándo y con qué cuidado. Eso es el plan de ejecución, y crece igual que la propuesta: un apartado por clase. Esta página explica el primero: convertir las partes del proyecto en actividades concretas, ordenarlas y ponerlas en un calendario real. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el apartado 1 del plan de ejecución: la lista de actividades con su orden, sus dependencias, su duración y el calendario.

**Antes necesitáis:** la propuesta técnica, sobre todo las partes del proyecto (apartado 5) y los criterios de aceptación (apartado 9).

## 1. El plan de ejecución

| Apartado | Qué contiene | Dónde se explica |
|---|---|---|
| 1 | Actividades, orden y calendario | Esta página |
| 2 | Recursos, logística y responsables de cada actividad | Recursos, logística y responsables |
| 3 | Permisos, riesgos y prevención | Permisos, riesgos y prevención |
| 4 | Imprevistos y soluciones | Imprevistos y el plan completo |

## 2. De las partes a las actividades

Una **parte** del proyecto es un bloque («puestos públicos»). Una **actividad** es algo que una persona hace y termina («instalar el SSD y la memoria en PUB-01»). Cada parte se divide en actividades. Una actividad está bien escrita si:

1. **Empieza por un verbo** y termina en algo comprobable.
2. **Cabe en una jornada** de trabajo. Si no, se parte.
3. **Dice cuándo está hecha:** una frase que otra persona pueda comprobar.

No olvidéis las actividades que no son técnicas: pedir material, recoger llaves, avisar al cliente, documentar, explicar el resultado.

## 3. El orden: secuencias y dependencias

Algunas actividades no pueden empezar hasta que otra termine: es una **dependencia**. Con ellas se forma la **secuencia**. Además, algunas cosas tardan aunque nadie trabaje en ellas: el material tarda en llegar, un permiso tarda en concederse. Eso también va en el calendario.

## 4. El calendario: temporizar de verdad

**Temporizar** es poner cada actividad en días concretos. Para que el calendario sea real:

- **Contad con cuándo se puede trabajar:** horario del cliente, días festivos, vuestras clases.
- **Contad con los plazos de otros:** envío del material, respuesta del ayuntamiento.
- **Dejad margen** antes de la fecha de entrega.
- **Dibujadlo:** un **diagrama de Gantt** (actividades en filas, días en columnas, barras para la duración) se entiende de un vistazo. Basta una hoja de cálculo.

## Paso a paso

1. **Coged cada parte** y escribid sus actividades con verbo, resultado y «hecha cuando».
2. **Añadid las actividades no técnicas:** pedidos, permisos, avisos, documentación, entrega.
3. **Marcad dependencias:** de cada actividad, qué tiene que estar antes.
4. **Estimad la duración** en horas, y los plazos de espera en días.
5. **Mirad el calendario real:** cuándo se puede trabajar en el sitio y cuándo no.
6. **Dibujad el Gantt.**
7. **Comprobad:** ¿termina antes de la fecha límite con margen? Si no, decidid qué se mueve.

## Errores comunes

- **Actividades enormes** («hacer la red»).
- **Olvidar los plazos de espera** de pedidos y permisos.
- **Un calendario ideal** que ignora festivos, horarios del cliente o vuestras clases.
- **Todo en paralelo,** sin respetar dependencias.

## Resuelto con la biblioteca de Valdecierzo

Supuesto del ejemplo: la biblioteca está cerrada por las mañanas y el trabajo se hace en dos mañanas de una misma semana, después de que llegue el material.

### 1.1 Actividades (extracto)

| Nº | Actividad | Parte | Hecha cuando | Depende de | Duración |
|---|---|---|---|---|---|
| A1 | Confirmar el presupuesto con el ayuntamiento | — | Hay aprobación por escrito | — | Espera de hasta 10 días |
| A2 | Pedir material (SSD, memoria, punto de acceso, cable) | — | Pedido confirmado | A1 | 0,5 h + 3 días de envío |
| A3 | Pedir llaves y permiso para trabajar por la mañana | — | Llaves recogidas para los días acordados | A1 | Espera de hasta 5 días |
| A4 | Preparar USB de instalación y la configuración de los puestos en el aula | PA1 | Probado en un equipo del aula | — | 2 h |
| A5 | Cambiar disco y memoria en PUB-01 … PUB-04 | PA1 | Los cuatro arrancan y reconocen 8 GB | A2, A3 | 2 h |
| A6 | Instalar y configurar el sistema en los cuatro | PA1 | Escritorio sencillo y restauración al reiniciar comprobada | A4, A5 | 3 h |
| A7 | Separar redes en el router | PA2 | Pruebas de N3 superadas | A3, acceso al router | 2 h |
| A8 | Conectar la toma de arriba e instalar el punto de acceso | PA2 | Pruebas de N2 superadas | A2, A3, permiso del cable | 2 h |
| A9 | Impresora en red y en los puestos | PA3 | Pruebas de N4 superadas | A6, A7 | 1 h |
| A10 | Pruebas de aceptación con Elena | PA4 | Hoja de pruebas firmada | A6-A9 | 1 h |
| A11 | Documentación final y hoja de ayuda | PA4 | Entregadas a Elena | A10 | 2 h |

### 1.2 Gantt (simplificado)

```plaintext
                      Sem 1        Sem 2        Sem 3
                      L M X J V    L M X J V    L M X J V
A1 Aprobación         ██████████   █
A2 Pedido + envío                  ████
A3 Llaves y permiso                ███
A4 Preparar USB       ██
A5-A6 Puestos                                   ██           (martes, mañana)
A7-A8 Red y wifi                                  ██         (jueves, mañana)
A9-A10 Impresora y pruebas                        ██         (jueves, mañana)
A11 Documentación                                    ██
```

Margen: la semana 4 queda libre antes de la fecha límite acordada.

## Plantilla para vuestro trabajo

**1.1 Actividades**

| Nº | Actividad (verbo + resultado) | Parte | Hecha cuando | Depende de | Duración (horas o días de espera) |
|---|---|---|---|---|---|
| A1 | | | | | |

**1.2 Calendario** (Gantt en hoja de cálculo o dibujado), con los días en que no se puede trabajar marcados.

Fecha límite y margen que queda:

## Antes de darlo por terminado

- [ ] Cada parte del proyecto tiene sus actividades.
- [ ] Están las actividades no técnicas: pedidos, permisos, avisos, documentación.
- [ ] Cada actividad tiene verbo, «hecha cuando» y cabe en una jornada.
- [ ] Las dependencias se respetan en el calendario.
- [ ] El calendario usa días reales y cuenta con los plazos de espera.
- [ ] Queda margen antes de la fecha límite.
