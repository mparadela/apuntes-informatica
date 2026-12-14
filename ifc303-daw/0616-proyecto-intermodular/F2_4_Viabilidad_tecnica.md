# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 4. ¿Se puede hacer? Viabilidad técnica

Diseño · Apartado 9 de la propuesta técnica · RA2.b · 2º DAW

*Antes de construir, hay que comprobar que lo que habéis decidido se puede hacer con lo que hay: los dispositivos, la red, los datos, el equipo y el tiempo. La pregunta no es «¿se puede programar?», sino «¿funciona aquí?». Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. Qué se comprueba

| Aspecto | La pregunta |
|---|---|
| Dispositivos | ¿Funciona en los dispositivos que se van a usar, tal como están? |
| Red | ¿Hay conexión donde se usa? |
| Datos | ¿Ven lo mismo varias personas a la vez? ¿Qué pasa si dos hacen lo mismo al mismo tiempo? |
| Infraestructura | ¿El servidor o el alojamiento permite lo que necesitamos? |
| Equipo y tiempo | ¿Sabemos hacerlo en el tiempo que hay? |

Se revisan las decisiones de los apartados 4, 5 y 6 (origen de los datos, tipo de aplicación, stack).

## 2. El semáforo

- **Verde:** comprobado. Lo hemos probado y funciona.
- **Ámbar:** posible, pero depende de algo que no controlamos o que no hemos probado.
- **Rojo:** tal como está, no funciona. Hay que cambiar algo.

¿En qué os basáis? **Probado > documentación oficial > suposición.** Un verde que nadie ha probado es una suposición.

## 3. La prueba de concepto

Es la prueba más pequeña que responde a una pregunta, a menudo sin programar nada. ¿Hay cobertura en el refugio? Ir y abrir una web desde el móvil.

- Antes de probar, escribid **qué esperáis** que pase.
- Apuntad **lo que pasa de verdad**, aunque no os guste.
- Foto o captura: es la evidencia.

## 4. Cuando algo sale en rojo

| Opción | Qué es |
|---|---|
| Cambiar la decisión | Otra forma de hacer lo mismo |
| Pedírselo al cliente | Algo que solo él puede cambiar |
| Buscar otra vía | Otro dispositivo, otra pieza, otro paso |
| Asumir el riesgo | Seguir, con plan B y fecha límite |

Cada opción tiene un precio: dinero, tiempo, un requisito que se cumple peor o una dependencia del cliente. Si elegís una, decid cuál pagáis.

## 5. Errores comunes

- **Verdes por intuición.**
- **Probar en vuestro portátil** lo que se va a usar en otro sitio y con otro dispositivo.
- **Un rojo sin plan B,** o un plan B sin su precio.
- **No volver a los apartados 4, 5 y 6** cuando la viabilidad los cambia.

## La ficha, resuelta con Patitas

### 9.1 Pruebas

| Prueba | Qué esperábamos | Qué ha pasado | Evidencia |
|---|---|---|---|
| P1 · Abrir una web desde el móvil en el patio del refugio | Que cargue sin problema | Carga, pero tarda unos 8 s; dentro de la nave no hay cobertura | Captura 1 |
| P2 · Abrir una página de prueba en el navegador de un Android y de un iPhone | Que se vea igual | Se ve bien en los dos | Capturas 2 y 3 |
| P3 · Subir un PHP de prueba al alojamiento de la protectora y conectar a MySQL | Que funcione | No probado: todavía no tenemos acceso | — |
| P4 · Enviar un correo desde el alojamiento | Que llegue | No probado: depende de P3 | — |

### 9.2 Semáforo de las decisiones

| Decisión | Apartado | Color | En qué os basáis | Qué falta para el verde · plan B y su precio |
|---|---|---|---|---|
| Web adaptada al móvil | 5 | Verde | Probado (P2) | — |
| Red en el refugio | — | Ámbar | Probado (P1): lento en el patio, nada en la nave | Plan B: la coordinadora mira el cuadrante antes de entrar en la nave. Precio: la página del cuadrante tiene que ser muy ligera (RNF-05) |
| Alojamiento con PHP y MySQL | 6 | Ámbar | Suposición: el cliente dijo que lo pregunta | Que nos den acceso. Plan B: un alojamiento barato nuevo; precio: un coste mensual en el presupuesto |
| Dos personas a la vez por la última plaza | 4 · 8 | Ámbar | Documentación oficial: la base de datos puede impedir que se supere el número de plazas | Probarlo en cuanto exista la API |
| Aviso por correo | 8 | Ámbar | No probado (P4) | Probarlo pronto. Plan B: la baja se marca en el cuadrante; precio: la coordinadora no se entera si no lo mira |
| Stack: ¿lo sabemos hacer? | 6 | Verde | Lo hemos usado en prácticas de otros módulos | — |

### 9.3 Lo que solo puede resolver el cliente

| Pregunta al cliente | Qué prueba la ha destapado | Respuesta | Qué decisión cambia |
|---|---|---|---|
| ¿Nos podéis dar acceso al alojamiento web? | P3 | Pendiente | Stack y presupuesto |
| ¿Podéis mirar el cuadrante antes de entrar en la nave? | P1 | «Sí, lo miro al llegar» | Confirma el plan B de la red |

## Plantilla para vuestro trabajo

**9.1 Pruebas**

| Prueba | Qué esperábamos | Qué ha pasado (mensaje exacto si lo hay) | Evidencia |
|---|---|---|---|
| P1 · | | | |

**9.2 Semáforo de las decisiones**

| Decisión | Apartado | Color | En qué os basáis | Qué falta para el verde · plan B y su precio |
|---|---|---|---|---|
| | | | | |

**9.3 Lo que solo puede resolver el cliente**

| Pregunta al cliente | Qué prueba la ha destapado | Respuesta | Qué decisión cambia |
|---|---|---|---|
| | | | |
