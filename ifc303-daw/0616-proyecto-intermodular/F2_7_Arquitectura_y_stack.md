# 0616 · Proyecto Intermodular (DAW)

## Fase 2 · 7. Arquitectura y stack justificado

Diseño · Apartado 12 de la propuesta técnica (cierra el 6) · RA2.h · RA2.b · 2º DAW

*La arquitectura dice qué piezas tiene la aplicación, dónde se ejecuta cada una y qué se dicen entre ellas. El stack es la tecnología de cada pieza, y se justifica. Los ejemplos usan Patitas, la aplicación ficticia de turnos de voluntariado de una protectora.*

## 1. Piezas y flechas

Una **pieza** es algo que se ejecuta en un sitio: el navegador del móvil, una API en un servidor, una base de datos, un servicio externo de correo. Cada **flecha** lleva datos y dice cómo viajan. Se dibuja en baja fidelidad: cajas y flechas.

De cada pieza, cuatro cosas:

1. **Qué hace,** en una frase y sin nombrar tecnología.
2. **Dónde se ejecuta:** el móvil, un servidor, un servicio externo.
3. **Con quién habla** y qué datos viajan por cada flecha.
4. **Qué la exige:** un requisito funcional, uno no funcional o una historia. Si ninguno la exige, sobra. Si un requisito no pasa por ninguna pieza, falta una.

## 2. Justificar un stack: cuatro preguntas

1. **¿Lo hemos probado?** Lo probado vale más que lo supuesto.
2. **¿Sabemos hacerlo** en el tiempo que hay, con lo que ya hemos usado de verdad?
3. **¿Encaja con el proyecto?** Dispositivos, red, datos personales, quién lo mantendrá.
4. **¿Qué descartamos y por qué?** La alternativa, con su motivo.

«Porque es la más usada» no es una razón por sí sola. Cada elección lleva el color del semáforo de la viabilidad y en qué se basa.

## 3. Puntos débiles

Toda arquitectura tiene puntos por donde puede fallar: la red, un servicio externo, el servidor. Nombrarlos con su plan B y su coste es parte del diseño, no una confesión.

## 4. Errores comunes

- **Piezas que no responden a ningún requisito,** añadidas porque quedan bien.
- **Flechas sin datos.**
- **Un stack elegido por moda** o porque lo usa una gran empresa.
- **Un verde sin prueba.**
- **Olvidar actualizar el apartado 6** con el stack definitivo.

## La ficha, resuelta con Patitas

### 12.1 Diagrama y piezas

```plaintext
┌──────────────────┐   HTTPS · formularios   ┌──────────────────────┐  consultas SQL  ┌──────────────┐
│ Navegador del    │ ──────────────────────▶ │ Aplicación web       │ ──────────────▶ │ Base de      │
│ móvil            │ ◀────────────────────── │ (alojamiento de la   │ ◀────────────── │ datos        │
│ (voluntarias y   │   páginas HTML          │  protectora)         │                 │ (mismo       │
│  coordinadora)   │                         └──────────┬───────────┘                 │ alojamiento) │
└──────────────────┘                                    │ aviso de baja               └──────────────┘
                                                        ▼
                                             ┌──────────────────────┐
                                             │ Correo del           │
                                             │ alojamiento          │
                                             └──────────────────────┘
```

| Pieza | Qué hace | Dónde se ejecuta | Con quién habla | Qué la exige |
|---|---|---|---|---|
| Interfaz web | Muestra los turnos, el cuadrante y los formularios | Navegador del móvil | Aplicación web (HTTPS) | RF-01 a RF-04, RNF-04 |
| Aplicación web | Comprueba quién entra, aplica las reglas (plazas, bajas) y genera las páginas | Alojamiento de la protectora | Interfaz, base de datos, correo | RF-02, RF-03, RF-07, HU-01 CA2 |
| Base de datos | Guarda personas, turnos e inscripciones | Mismo alojamiento | Aplicación web | Modelo de datos (apartado 10) |
| Correo | Envía el aviso de baja de última hora | Servicio de correo del alojamiento | Aplicación web | RF-08 |

### 12.2 Stack justificado

| Pieza | Tecnología | Por qué | Descartada y por qué | Color |
|---|---|---|---|---|
| Interfaz | HTML, CSS y algo de JavaScript, sin framework | Pocas pantallas y ligeras para la red lenta del refugio (RNF-05); lo hemos hecho en otros módulos | Aplicación nativa: dos versiones, instalación y tiendas, para cuatro pantallas | Verde: lo hemos hecho |
| Aplicación | PHP | Lo hemos usado en prácticas y es lo que suele ofrecer un alojamiento sencillo | Node.js: no sabemos si el alojamiento lo permite | Ámbar: falta acceso al alojamiento |
| Base de datos | MySQL | Los datos se relacionan (personas, turnos, inscripciones) y la hemos usado | Hoja de cálculo compartida: dos personas escriben a la vez y no hay control | Ámbar: igual que la anterior |
| Correo | Función de envío del alojamiento | No añade otro servicio ni otro coste | Servicio de correo externo: otra cuenta y otro coste | Ámbar: sin probar |

Apartado 6 actualizado: «PHP y MySQL en el alojamiento de la protectora, interfaz web sin framework; justificado en el 12».

### 12.3 Puntos débiles y plan B

| Punto débil | Qué pasa si falla | Plan B | Lo que cuesta o de quién depende |
|---|---|---|---|
| El alojamiento no permite PHP y MySQL | No hay dónde poner la aplicación | Contratar un alojamiento sencillo | Un coste mensual; lo decide la protectora |
| El correo no sale | La coordinadora no se entera de las bajas | Las bajas se marcan en el cuadrante | Depende de que la coordinadora lo mire |

## Plantilla para vuestro trabajo

**12.1 Diagrama y piezas:** dibujad el diagrama con lo que prefiráis; cada flecha dice qué datos viajan y cómo.

| Pieza | Qué hace | Dónde se ejecuta | Con quién habla | RF, RNF o historia que la exige |
|---|---|---|---|---|
| | | | | |

**12.2 Stack justificado**

| Pieza | Tecnología elegida | Por qué (razón comprobable) | Alternativa descartada y por qué | Color y en qué se basa |
|---|---|---|---|---|
| | | | | |

**12.3 Puntos débiles y plan B**

| Punto débil | Qué pasa si falla | Plan B | Lo que cuesta o de quién depende |
|---|---|---|---|
| | | | |
