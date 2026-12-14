# 1713 · Proyecto Intermodular (SMR)

## Fase 4 · 2. Comprobar la calidad: las pruebas

La ejecución y el seguimiento · RA4.b · 2º SMR

*Que algo esté instalado no quiere decir que esté bien. Esta página explica cómo verificar la calidad de lo que se hace: pruebas de cada actividad, pruebas de aceptación con el cliente y cómo dejar constancia de los resultados. Los ejemplos usan la biblioteca de Valdecierzo, el caso inventado de esta guía.*

## Qué vais a conseguir

**Resultado:** la hoja de pruebas del proyecto, con las pruebas de cada actividad y las de aceptación, sus resultados y sus evidencias.

**Antes necesitáis:** los criterios de aceptación de la propuesta (apartado 9) y el «hecha cuando» de cada actividad del plan.

## 1. Dos niveles de prueba

| Nivel | Qué comprueba | Quién la hace | Cuándo |
|---|---|---|---|
| Prueba de actividad | Que cada actividad está bien hecha («hecha cuando») | Quien revisa la actividad, no quien la hizo | Al terminar la actividad |
| Prueba de aceptación | Que cada necesidad del cliente está cubierta | El equipo, con el cliente delante | Al final, antes de entregar |

## 2. Pruebas típicas en sistemas y redes

| Qué se prueba | Cómo | Resultado que vale |
|---|---|---|
| Hardware | Arranque, reconocimiento de memoria y disco, estado SMART | Todo reconocido, sin errores |
| Cableado | Comprobador de cable en cada latiguillo y toma | Continuidad en todos los hilos, en orden |
| Conectividad | `ping` a la puerta de enlace y a una dirección de internet | Sin pérdidas |
| Velocidad | Una herramienta como `iperf3` entre dos equipos, o una prueba de velocidad | Lo esperado según el equipo y el contrato |
| Wifi | Conectarse y navegar en cada punto donde se necesita | Navegación normal |
| Separación de redes | Intentar llegar a un equipo de la otra red | No responde |
| Servicios | Usar el servicio como lo usaría el cliente (imprimir, entrar en una carpeta) | Funciona sin ayuda |
| Seguridad | Contraseñas por defecto cambiadas, actualizaciones aplicadas | Comprobado |

Ejemplo de prueba de separación de redes, desde un portátil conectado a la wifi pública:

```bash
ping -c 4 192.168.10.10
```

```text
4 packets transmitted, 0 received, 100% packet loss
```

Aquí el 100 % de pérdida es el resultado **bueno**: el equipo de gestión no es accesible desde la red pública.

## 3. Cómo se registra una prueba

Cada prueba tiene: qué se prueba, cómo, qué resultado se espera, qué ha salido, si pasa o no y la evidencia (captura, foto, salida del comando). Una prueba que falla **no se borra**: se registra, se corrige y se vuelve a probar, y se anotan los dos intentos.

## Paso a paso

1. **Pasad a la hoja de pruebas** el «hecha cuando» de cada actividad y los criterios de aceptación.
2. **Para cada prueba,** escribid el cómo y el resultado esperado antes de hacerla.
3. **Haced las pruebas de actividad** al terminar cada una. Las hace quien revisa.
4. **Si falla:** se registra, se corrige (ver «Desviaciones») y se repite.
5. **Preparad la sesión de aceptación** con el cliente: orden de las pruebas y qué necesita ver.
6. **Haced las pruebas de aceptación** con el cliente y pedidle que firme la hoja.

## Errores comunes

- **Que pruebe quien lo ha hecho.**
- **Resultados vagos** («funciona»).
- **Borrar las pruebas que fallan.**
- **Probar desde vuestro equipo** lo que el cliente usará desde otro.
- **Hacer la aceptación sin el cliente.**

## Resuelto con la biblioteca de Valdecierzo

### Hoja de pruebas (extracto)

| Nº | Qué se prueba | Cómo | Esperado | Resultado | ¿Pasa? | Evidencia |
|---|---|---|---|---|---|---|
| T-A5 | Memoria y disco en PUB-01 … 04 | BIOS y `lsblk` | 8 GB y SSD en los cuatro | 8 GB y SSD en los cuatro | Sí | Fotos 5-8 |
| T-A6 | Restauración al reiniciar | Crear un archivo en el escritorio y reiniciar | El archivo desaparece | Desaparece en los cuatro | Sí | Capturas 9-12 |
| T-A8 (1.º intento) | Cable de la toma de arriba | Comprobador | Continuidad en los 8 hilos | Falla el hilo 7 | No | Foto 13 |
| T-A8 (2.º intento) | El mismo, tras volver a crimpar | Comprobador | Continuidad en los 8 hilos | Correcto | Sí | Foto 14 |
| AC-N1 | Arranque de los puestos | Cronómetro, botón a navegador abierto | Menos de 1 min | 38 a 45 s | Sí | Vídeo 1 |
| AC-N2 | Wifi en la sala infantil | `ping` y una web pesada desde tres mesas | Sin pérdidas, la web carga | Sin pérdidas, carga | Sí | Capturas 15-17 |
| AC-N3 | Separación de redes | `ping` a G1 desde la wifi pública | Sin respuesta | 100 % de pérdida | Sí | Captura 18 |
| AC-N4 | Impresión del público | Elena mira mientras alguien imprime desde PUB-02 | Sale sin ayuda | Sale | Sí | — |

Firma de la clienta y fecha: Elena, jueves de la semana 3.

## Plantilla para vuestro trabajo

**Hoja de pruebas**

| Nº | Qué se prueba | Cómo | Esperado | Resultado | ¿Pasa? | Evidencia |
|---|---|---|---|---|---|---|
| | | | | | | |

Firma del cliente y fecha:

## Antes de darlo por terminado

- [ ] Cada actividad tiene su prueba, hecha por quien la revisa.
- [ ] Cada necesidad tiene su prueba de aceptación.
- [ ] El resultado esperado estaba escrito antes de probar.
- [ ] Las pruebas que fallaron están registradas, con su repetición.
- [ ] Cada prueba tiene evidencia.
- [ ] El cliente ha visto las pruebas de aceptación y ha firmado.
