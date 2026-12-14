# 1713 · Proyecto Intermodular (SMR)

## Fase 2 · 4. ¿Se puede hacer? Viabilidad técnica

La propuesta · Apartado 4 de la propuesta técnica · RA2.e · 2º SMR

*Antes de comprometerse con un cliente hay que comprobar que lo elegido funciona aquí: con estos equipos, en este edificio, con este router y con el tiempo y los conocimientos que tiene el equipo. La pregunta no es «¿existe?», sino «¿funciona en este sitio?». Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** el apartado 4 de la propuesta técnica: las pruebas que habéis hecho, un semáforo de cada decisión y lo que solo puede resolver el cliente.

**Antes necesitáis:** el apartado 3 (solución elegida para cada necesidad).

## 1. Qué se comprueba en un proyecto de sistemas y redes

| Aspecto | La pregunta | Ejemplos |
|---|---|---|
| Compatibilidad | ¿Encajan las piezas con lo que hay? | Tipo y máximo de memoria que admite la placa, conexión del disco, requisitos del sistema operativo |
| Físico | ¿Cabe y llega? | Distancias de cable (en cableado de par trenzado, el canal no debe pasar de 100 m), paso de cables, sitio en el armario |
| Cobertura | ¿Llega la señal donde hace falta? | Wifi a través de muros, interferencias con otras redes |
| Eléctrico | ¿Hay enchufes y potencia? | Enchufes cerca, regletas encadenadas, consumo de los equipos |
| Equipos de red | ¿Permiten lo que necesitamos? | Red de invitados, VLAN, acceso de administración |
| Software y licencias | ¿Se puede usar legalmente? | Licencias libres o de pago, condiciones de uso |
| Equipo y tiempo | ¿Sabemos hacerlo en el tiempo que hay? | Algo que nunca habéis configurado necesita tiempo de prueba |

## 2. El semáforo

- **Verde:** comprobado. Lo hemos probado y funciona.
- **Ámbar:** posible, pero depende de algo que no controlamos o que no hemos probado.
- **Rojo:** tal como está, no funciona. Hay que cambiar algo.

¿En qué os basáis? **Probado > documentación oficial > suposición.** Un verde que nadie ha probado es una suposición.

## 3. La prueba de concepto

Es la prueba más pequeña que responde a una pregunta. ¿Llega la wifi arriba? Poner un punto de acceso en la escalera y medir desde la sala. ¿Funciona la distribución en un P1? Arrancarla desde un USB sin instalar nada.

1. Antes de probar, escribid **qué esperáis**.
2. Apuntad **lo que pasa de verdad**, con el mensaje exacto si sale un error.
3. Guardad la **evidencia**: foto, captura o la salida de un comando.

Para la red, algunas pruebas típicas:

```bash
ping -c 4 192.168.1.1
```

```text
4 packets transmitted, 4 received, 0% packet loss
```

Si hay pérdida de paquetes o tiempos muy variables, la conexión no es fiable. Para medir velocidad entre dos equipos de la red se puede usar una herramienta como `iperf3`, que hay que instalar en los dos extremos.

## 4. Cuando algo sale en rojo

| Opción | Qué es |
|---|---|
| Cambiar la decisión | Otra alternativa del apartado 3 |
| Pedírselo al cliente | Algo que solo él puede cambiar o conseguir |
| Buscar otra vía | Otra pieza, otro camino para el cable |
| Asumir el riesgo | Seguir, con plan B y fecha límite |

Cada opción tiene un precio (dinero, tiempo, una necesidad que se cumple peor). Si elegís una, decid cuál pagáis.

## Paso a paso

1. **Haced la lista de decisiones** de los apartados 2 y 3 que tienen algo que comprobar.
2. **Para cada una, la pregunta de viabilidad** y en qué aspecto de la tabla cae.
3. **Diseñad la prueba más pequeña** que la responda. Si no se puede probar, buscad documentación oficial.
4. **Haced las pruebas** con lo que esperáis escrito antes.
5. **Semáforo:** color, en qué os basáis y, si no es verde, qué falta y cuál es el plan B con su precio.
6. **Preguntas para el cliente** que han salido de las pruebas.
7. **Volved a los apartados 2 y 3** si algo ha cambiado.

## Errores comunes

- **Verdes por intuición.**
- **Probar en otro sitio** lo que se va a usar aquí (la wifi en clase no dice nada de la biblioteca).
- **Un rojo sin plan B,** o un plan B sin su precio.
- **No volver a cambiar la solución** cuando la viabilidad dice que no funciona.

## Resuelto con la biblioteca de Valdecierzo

### 4.1 Pruebas

| Prueba | Qué esperábamos | Qué ha pasado | Evidencia |
|---|---|---|---|
| V1 · Arrancar la distribución Linux desde USB en P1, sin instalar | Que arranque y se pueda navegar | Arranca y navega; con el disco mecánico y 4 GB va justa | Fotos 1 y 2 |
| V2 · Manual de la placa de P1-P4 | Que admita 8 GB | Admite hasta 8 GB, dos módulos del mismo tipo que los actuales | Manual del fabricante (enlace y fecha) |
| V3 · Comprobar la toma de red de arriba con un comprobador | Que llegue al cuarto de abajo | Llega a una caja junto a la escalera, sin conectar a nada | Foto 3 |
| V4 · `ping` desde un portátil en la sala infantil, por wifi | Que no haya pérdidas | 25 % de paquetes perdidos | Captura 4 |
| V5 · Menú del router de la operadora | Que tenga red de invitados aislada | No lo sabemos: Elena no tiene la contraseña de administración | — |

### 4.2 Semáforo

| Decisión | Apartado | Color | En qué os basáis | Qué falta para el verde · plan B y su precio |
|---|---|---|---|---|
| Reutilizar P1-P4 con SSD, 8 GB y Linux | 3 · N1 | Verde | Probado (V1) y manual (V2) | — |
| Punto de acceso arriba por la toma existente | 3 · N2 | Ámbar | Probado (V3): la toma existe pero no está conectada abajo | Conectarla a la red con un cable de unos 3 m. Precio: poco, pero hay que confirmar que se puede pasar el cable |
| Separar redes con la red de invitados del router | 3 · N3 | Ámbar | V5: no hemos podido entrar | Que la operadora o el ayuntamiento den acceso. Plan B: router propio con redes separadas; precio: unos 80 € más (inventado) |
| Impresora de red para el público | 3 · N4 | Verde | Tiene puerto de red (visita) | — |
| ¿Sabemos configurar redes separadas? | — | Ámbar | Lo hemos visto en otro módulo, nunca en un router de operadora | Prueba en el aula con un router parecido |

### 4.3 Lo que solo puede resolver el cliente

| Pregunta | Qué prueba la ha destapado | Respuesta | Qué decisión cambia |
|---|---|---|---|
| ¿Quién tiene la contraseña de administración del router? | V5 | Pendiente: Elena lo pregunta al ayuntamiento | Red de invitados o router propio |
| ¿Se puede pasar un cable de 3 m por la pared junto a la escalera? | V3 | «Hay que preguntar al ayuntamiento, el edificio es antiguo» | Permisos (Fase 3) |

## Plantilla para vuestro trabajo

**4.1 Pruebas**

| Prueba | Qué esperábamos | Qué ha pasado (mensaje exacto si lo hay) | Evidencia |
|---|---|---|---|
| V1 · | | | |

**4.2 Semáforo**

| Decisión | Apartado | Color | En qué os basáis (probado, documentación, suposición) | Qué falta para el verde · plan B y su precio |
|---|---|---|---|---|
| | | | | |

**4.3 Lo que solo puede resolver el cliente**

| Pregunta | Qué prueba la ha destapado | Respuesta | Qué decisión cambia |
|---|---|---|---|
| | | | |

## Antes de darlo por terminado

- [ ] Cada decisión con algo que comprobar tiene su prueba o su documentación oficial.
- [ ] Antes de cada prueba está escrito qué esperabais.
- [ ] Cada prueba tiene evidencia.
- [ ] Ningún verde se apoya en una suposición.
- [ ] Cada ámbar o rojo tiene plan B y su precio.
- [ ] Si algo ha cambiado, los apartados 2 y 3 están actualizados.
