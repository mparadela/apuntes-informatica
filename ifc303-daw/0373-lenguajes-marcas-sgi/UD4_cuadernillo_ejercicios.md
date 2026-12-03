# UD4 — Scripting de cliente · Cuadernillo de ejercicios

**0373 · Lenguajes de Marcas y SGI** · 1º DAW · Curso 2026-27 · RA3 (3.a-3.f)

---

## Cómo usar este cuadernillo

Este cuadernillo es para practicar por tu cuenta lo que se explica en los **apuntes de la UD4**. Los ejercicios son nuevos: no repiten los ejemplos de los apuntes ni lo que se hace en clase. Puedes resolverlos con solo los apuntes delante.

Para los ejercicios de página (los que usan `document`) necesitas la **página de trabajo** que está al principio de los apuntes (`index.html`, con su `css/estilos.css` y un archivo vacío `js/principal.js`). Escribe tu solución en `js/principal.js`, abre la página en el navegador y mira la **Consola** (F12). Los ejercicios de «solo lenguaje» (sin página) puedes probarlos igual: escríbelos en `js/principal.js` y mira la Consola. En cada ejercicio, el recuadro «salida» te dice **qué debe aparecer** para que compruebes tu resultado.

Los ejercicios tienen un indicador de dificultad:

- 🟢 **Básico**: aplicar directamente una idea. Si te cuesta, vuelve a los apuntes.
- 🟡 **Medio**: combinar ideas en un caso distinto.
- 🔴 **Avanzado (ampliación)**: opcional, para ir más allá.
- 🔍 **Auditoría**: te damos un código completo y debes **leerlo y emitir un juicio razonado**: qué hace, qué falla (si algo falla), qué cambiarías y por qué, ordenado por gravedad. El código puede tener errores, o estar bien, o haber sido generado por una IA; no te decimos cuál. Esta es la misma habilidad que se evalúa en la prueba escrita.

Cada ejercicio indica el criterio que refuerza (CE). Las soluciones están al final, en un apartado aparte: **intenta cada ejercicio antes de mirarlas**, y cuando mires una solución, compara el razonamiento y no solo el resultado. En las soluciones de las auditorías encontrarás la lista completa de hallazgos ordenada por gravedad y la versión corregida del código.

### Índice

| Bloque | Apartado de los apuntes | Ejercicios |
|---|---|---|
| 1. Sintaxis básica | 1 y 2 | 1.1 🟢 · 1.2 🟡 · 1.3 🔴 · 1.4 🔍 |
| 2. Decisiones y bucles | 3 | 2.1 🟢 · 2.2 🟡 · 2.3 🔴 · 2.4 🔍 |
| 3. Seleccionar elementos | 4 | 3.1 🟢 · 3.2 🟡 · 3.3 🔴 · 3.4 🔍 |
| 4. Contenido y atributos | 5 | 4.1 🟢 · 4.2 🟡 · 4.3 🔴 · 4.4 🔍 |
| 5. Eventos y creación de elementos | 6 | 5.1 🟢 · 5.2 🟡 · 5.3 🔴 · 5.4 🔍 |
| 6. Eliminar elementos | 7 | 6.1 🟢 · 6.2 🟡 · 6.3 🔴 · 6.4 🔍 |
| 7. Estilos | 8 | 7.1 🟢 · 7.2 🟡 · 7.3 🔴 · 7.4 🔍 |

---

## Bloque 1 · Sintaxis básica

### Ejercicio 1.1 🟢 Variables y plantillas
*Refuerza: CE 3.b*

Escribe un script que haga lo siguiente: declara una constante `ciclo` con el texto `'DAW'` y una variable `curso` con el número 1. Muestra en la Consola `Estudias DAW, curso 1` usando una **plantilla de texto** (comillas invertidas). Después, **sube de curso** (suma 1 a la variable) y muestra la frase de nuevo. Por último, muestra el tipo de `ciclo` y el de `curso` con `typeof`.

Debe aparecer:

```text
Estudias DAW, curso 1
Estudias DAW, curso 2
string
number
```

### Ejercicio 1.2 🟡 Lista de objetos y una función
*Refuerza: CE 3.b*

Tienes esta lista de módulos, cada uno con su nombre y sus horas semanales:

```javascript
const modulos = [
  { nombre: 'Programación', horas: 8 },
  { nombre: 'Bases de datos', horas: 6 },
  { nombre: 'Lenguajes de marcas', horas: 4 }
];
```

Escribe una función `totalHoras(lista)` que **reciba una lista como esa y devuelva la suma de las horas**. Después, usa un bucle para mostrar cada módulo con el formato `Programación: 8 h` y, al final, el total con una llamada a tu función. No se permite escribir el número 18 en el código.

Debe aparecer:

```text
Programación: 8 h
Bases de datos: 6 h
Lenguajes de marcas: 4 h
Total: 18 h
```

### Ejercicio 1.3 🔴 El texto más largo *(ampliación)*
*Refuerza: CE 3.b*

Escribe una función `masLarga(textos)` que reciba una lista de textos y **devuelva el más largo**. Para saber cuántas letras tiene un texto, un texto también tiene propiedad `length`: `'css'.length` vale 3. Si dos textos empatan, devuelve el primero. Prueba la función con las dos llamadas siguientes.

```javascript
console.log(masLarga(['css', 'html', 'javascript', 'xml']));
console.log(masLarga(['uno']));
```

Debe aparecer:

```text
javascript
uno
```

### Ejercicio 1.4 🔍 Auditoría: ¿aprueba el alumno?
*Refuerza: CE 3.b*

Este código lo ha escrito alguien que pretende calcular la media de una lista de notas y decir si el alumno aprueba. Léelo con atención. Sin ejecutarlo primero, **explica qué hace cada función, qué problemas tiene (si los tiene), qué cambiarías y por qué**, y ordena los problemas **de más a menos grave**. Después ejecútalo y comprueba si lo que dice la Consola coincide con lo que habías previsto.

```javascript
// Calcula la media de una lista de notas y dice si el alumno aprueba.
var notas = [4, 7, 9, 3, 7];

function media(lista) {
  var suma = 0;
  for (var i = 0; i <= lista.length; i++) {
    suma = suma + lista[i];
  }
  return suma / lista.length;
}

function aprueba(m) {
  if (m == '5') {
    return 'Aprobado justo';
  }
  if (m > 5) {
    return 'Aprobado';
  }
  return 'Suspenso';
}

var m = media(notas);
console.log('Media: ' + m);
console.log(aprueba(m));
```

---

## Bloque 2 · Decisiones y bucles

### Ejercicio 2.1 🟢 ¿Es mayor de edad?
*Refuerza: CE 3.b*

Escribe una función `esMayorDeEdad(edad)` que devuelva `true` si la edad es 18 o más, y `false` en otro caso, usando `if` y `else`. Pruébala con 17, 18 y 40.

Debe aparecer:

```text
false
true
true
```

### Ejercicio 2.2 🟡 Aprobadas y media
*Refuerza: CE 3.b*

Con la lista de notas `[4, 7, 9, 3, 7]`, escribe un único bucle que calcule **cuántas notas son aprobadas (5 o más)** y **la suma de todas**. Después muestra el número de aprobadas sobre el total de notas y la media (suma entre número de notas). No uses números fijos en lugar de lo que puede calcularse de la lista.

Debe aparecer:

```text
Aprobadas: 3 de 5
Media: 6
```

### Ejercicio 2.3 🔴 Invertir una lista *(ampliación)*
*Refuerza: CE 3.b*

Escribe una función `invertir(lista)` que **devuelva una lista nueva con los mismos valores en orden inverso**, sin modificar la original. Pista: una lista tiene el método `unshift(valor)`, que añade el valor **al principio** (al contrario que `push`, que lo añade al final). Para mostrar la lista en una sola línea, usa el método `join(' ')`, que une los valores con un espacio entre ellos.

```javascript
console.log(invertir(['a', 'b', 'c', 'd']).join(' '));
console.log(invertir([1, 2, 3]).join(' '));
```

Debe aparecer:

```text
d c b a
3 2 1
```

### Ejercicio 2.4 🔍 Auditoría: clasificar notas
*Refuerza: CE 3.b*

Este código debe clasificar cada nota como Suspenso, Aprobado o Sobresaliente (9 o más) y contar los sobresalientes. Léelo y **di si hace lo que pretende**. Si no lo hace, **explica por qué**, en qué línea está el fallo y cómo lo arreglarías. Piensa qué notas de la lista de prueba deberían salir como sobresalientes antes de ejecutarlo.

```javascript
// Clasifica las notas de una lista y cuenta cuántas son sobresalientes.
const notas = [9.5, 6, 10, 4];
let sobresalientes = 0;

for (const nota of notas) {
  let categoria;
  if (nota >= 5) {
    categoria = 'Aprobado';
  } else if (nota >= 9) {
    categoria = 'Sobresaliente';
    sobresalientes += 1;
  } else {
    categoria = 'Suspenso';
  }
  console.log(nota + ': ' + categoria);
}
console.log('Sobresalientes: ' + sobresalientes);
```

---

## Bloque 3 · Seleccionar elementos

### Ejercicio 3.1 🟢 Tres selecciones
*Refuerza: CE 3.c*

Con la página de trabajo, escribe un script que muestre en la Consola, **cada cosa en una línea**: (1) el texto del primer `h2` de la página; (2) el valor del atributo `href` del enlace que está dentro del `footer`; (3) cuántos `li` hay dentro de `nav`.

Debe aparecer:

```text
Qué sé hacer
mailto:ana.martin@example.com
3
```

### Ejercicio 3.2 🟡 Lista numerada con la longitud de cada texto
*Refuerza: CE 3.c*

Selecciona todos los `li` de la lista de habilidades y muestra cada uno numerado desde 1, con el número de letras de su texto, con este formato: `1. HTML semántico (14 letras)`. Usa un `for` clásico, porque necesitas el índice. El número de letras de un texto es su propiedad `length`.

Debe aparecer:

```text
1. HTML semántico (14 letras)
2. Python (6 letras)
3. Windows y Linux (15 letras)
```

### Ejercicio 3.3 🔴 Una función segura para leer texto *(ampliación)*
*Refuerza: CE 3.c*

Escribe una función `textoDe(selector)` que reciba un selector, busque ese elemento y **devuelva su texto; si no existe, devuelve `'No encontrado'`** en lugar de provocar un error. Pruébala con estos tres selectores: `'h1'`, `'.no-existe'` y `'footer small'`.

Debe aparecer:

```text
Ana Martín
No encontrado
© 2026 Ana Martín
```

### Ejercicio 3.4 🔍 Auditoría: tres selecciones que no avisan
*Refuerza: CE 3.c*

Este script debería mostrar cuántos enlaces hay en el menú, la etiqueta del contenedor principal y el texto de la presentación. Lo ha escrito una persona con poca experiencia (o una IA). Se ejecuta **sin error**. Analízalo: ¿qué muestra y qué debería mostrar? **Para cada línea que falle, explica por qué y cómo se corrige.** Ordena los problemas por gravedad.

```javascript
// Muestra cuántos enlaces hay en el menú y el texto de la presentación.
const enlaces = document.querySelector('nav a');
console.log('Enlaces en el menú: ' + enlaces.length);

const contenido = document.getElementById('#contenido');
console.log('Contenido: ' + contenido);

const presentacion = document.querySelectorAll('.presentacion');
console.log('Presentación: ' + presentacion.textContent);
```

---

## Bloque 4 · Contenido y atributos

### Ejercicio 4.1 🟢 Cambiar el título
*Refuerza: CE 3.d*

Cambia el texto del `h1` a `Portfolio de Ana` y cambia también el título de la pestaña (`document.title`) al mismo texto. Muestra ambos en la Consola para comprobarlo.

Debe aparecer:

```text
Portfolio de Ana
Portfolio de Ana
```

### Ejercicio 4.2 🟡 Un atributo `title` para cada enlace del menú
*Refuerza: CE 3.d*

Para cada enlace del menú, añade un atributo `title` con el texto `Ir a ` seguido del texto del enlace. Después, recorre los enlaces de nuevo y muestra el valor del atributo `title` de cada uno.

Debe aparecer:

```text
Ir a Inicio
Ir a Sobre mí
Ir a Contacto
```

### Ejercicio 4.3 🔴 Habilidades en mayúsculas *(ampliación)*
*Refuerza: CE 3.d*

Cambia el texto de cada habilidad de la lista: debe pasar a mayúsculas y llevar al final ` ✔`. Un texto tiene el método `toUpperCase()`, que devuelve el mismo texto en mayúsculas (`'hola'.toUpperCase()` da `'HOLA'`). Después, muestra en la Consola el texto de cada habilidad.

Debe aparecer:

```text
HTML SEMÁNTICO ✔
PYTHON ✔
WINDOWS Y LINUX ✔
```

### Ejercicio 4.4 🔍 Auditoría: mostrar el último comentario
*Refuerza: CE 3.d*

Esta página muestra el último comentario que ha dejado un visitante, y escribe en la Consola cuántos enlaces hay en el mensaje. El texto del comentario viene de fuera (aquí está escrito en una constante para simplificar; imagina que lo ha escrito un visitante desconocido). Analiza el código: **¿es seguro? ¿hace lo que pretende? ¿qué fallos ves y cómo los corregirías?** Ordénalos por gravedad.

```javascript
// Muestra el último comentario recibido en la página.
const comentario = '<strong>Gana un premio</strong>, pulsa <a href="http://sorteo.invalid">aquí</a>';
const mensaje = document.querySelector('#mensaje');
mensaje.innerHTML = comentario;
console.log('Enlaces dentro del mensaje: ' + mensaje.querySelectorAll('a').length);

document.title = 'Comentario recibido';
const titulo = document.querySelector('h1');
console.log(titulo.textContent());
```

---

## Bloque 5 · Eventos y creación de elementos

### Ejercicio 5.1 🟢 Un saludo al pulsar
*Refuerza: CE 3.d*

Haz que, cuando se pulse el botón «Saludar», el párrafo `#mensaje` pase a mostrar `¡Hola, mundo!`. Usa una función con nombre y `addEventListener`.

Comprobación: pulsa el botón. El párrafo `#mensaje` debe contener: «¡Hola, mundo!».

### Ejercicio 5.2 🟡 Una habilidad más en cada pulsación
*Refuerza: CE 3.d*

Cada vez que se pulse el botón «Saludar», añade **al final de la lista de habilidades** un `li` nuevo con el texto `Habilidad 1`, `Habilidad 2`, `Habilidad 3`…, de modo que el número aumente en cada pulsación. Necesitarás una variable que lleve la cuenta.

Comprobación: tras pulsar el botón tres veces, la lista debe tener 6 elementos y el último debe ser «Habilidad 3».

### Ejercicio 5.3 🔴 Una lista de proyectos desde una lista de datos *(ampliación)*
*Refuerza: CE 3.d*

Tienes esta lista de proyectos:

```javascript
const proyectos = [
  { titulo: 'Portfolio', url: 'index.html' },
  { titulo: 'Blog', url: 'blog.html' },
  { titulo: 'Tienda', url: 'tienda.html' }
];
```

**Crea desde JavaScript** una lista `ul` en la que cada proyecto sea un `li` con un enlace dentro (texto = título, `href` = url). Colócala justo antes del botón «Saludar» y muestra en la Consola su `outerHTML`. Todo debe crearse con `createElement`, **sin usar `innerHTML`**.

Debe aparecer:

```text
<ul><li><a href="index.html">Portfolio</a></li><li><a href="blog.html">Blog</a></li><li><a href="tienda.html">Tienda</a></li></ul>
```

### Ejercicio 5.4 🔍 Auditoría: el botón que no hace nada
*Refuerza: CE 3.d*

Se pretende que cada vez que se pulse el botón «Saludar» se añada un elemento a la lista de habilidades. El autor dice «no funciona, pero no da ningún error». Analiza el código: **explica qué ocurre exactamente al cargar la página y al pulsar el botón, localiza todos los fallos y propón la corrección**. Ordénalos por gravedad.

```javascript
// Cada vez que se pulsa el botón, añade una habilidad a la lista.
const boton = document.querySelector('#saludar');
const lista = document.querySelector('#habilidades');

function nueva() {
  const li = document.createElement('li');
  li.textContent = 'Habilidad nueva';
  console.log('Elemento creado');
}

boton.addEventListener('click', nueva());
console.log('Escuchando el botón');
```

---

## Bloque 6 · Eliminar elementos

### Ejercicio 6.1 🟢 Quitar el enlace «Más sobre mí»
*Refuerza: CE 3.e*

Elimina de la página el párrafo `#mas-info`. Comprueba que ha desaparecido mostrando en la Consola lo que devuelve buscarlo otra vez.

Debe aparecer:

```text
null
```

### Ejercicio 6.2 🟡 Dejar en el menú solo la página actual
*Refuerza: CE 3.e*

Recorre los enlaces del menú y **elimina el `li` de cada enlace que no sea el de la página actual** (el que tiene `aria-current="page"`). Pista: un elemento tiene la propiedad `parentElement`, que es su elemento padre. Después, muestra cuántos `li` quedan en el menú y cuál es su texto.

Debe aparecer:

```text
1
Inicio
```

### Ejercicio 6.3 🔴 Borrar de uno en uno hasta vaciar *(ampliación)*
*Refuerza: CE 3.e*

Haz que cada pulsación del botón «Saludar» **elimine el último elemento** de la lista de habilidades. Cuando la lista se quede sin elementos, el párrafo `#mensaje` debe mostrar `No quedan habilidades`. Si la lista ya estaba vacía, pulsar de nuevo **no debe dar error**. Pista: `lista.children.length` es el número de hijos de la lista y `lista.lastElementChild` es el último.

Comprobación: tras pulsar el botón cuatro veces, deben quedar 0 elementos y el mensaje debe ser «No quedan habilidades».

### Ejercicio 6.4 🔍 Auditoría: vaciar la lista
*Refuerza: CE 3.e*

Este script pretende dejar vacía la lista de habilidades. Analízalo: **¿lo consigue?** Si no, razona **por qué** (puede ayudarte ir anotando, vuelta a vuelta, qué vale `i` y cuántos elementos hay) y propón dos formas de corregirlo, diciendo cuál prefieres.

```javascript
// Vacía la lista de habilidades quitando cada elemento.
const lista = document.querySelector('#habilidades');
for (let i = 0; i < lista.children.length; i++) {
  lista.children[i].remove();
}
console.log('Quedan: ' + lista.children.length);
```

---

## Bloque 7 · Estilos

### Ejercicio 7.1 🟢 Resaltar el título
*Refuerza: CE 3.f*

Añade al `h1` la clase `destacado` (definida en `estilos.css`) y muestra en la Consola su atributo de clase.

Debe aparecer:

```text
destacado
```

### Ejercicio 7.2 🟡 Interruptor de resaltado
*Refuerza: CE 3.f*

Al cargar la página, el botón «Cambiar tema» debe pasar a decir `Resaltar`. Al pulsarlo, debe **alternar la clase `destacado` en el párrafo de clase `presentacion`**; y el texto del botón debe ser `Quitar resaltado` cuando la clase esté puesta y `Resaltar` cuando no. Pista: `toggle` devuelve `true` o `false` según haya quedado la clase puesta o quitada.

Comprobación: tras una pulsación, la clase del párrafo debe ser «presentacion destacado» y el botón debe decir «Quitar resaltado».

### Ejercicio 7.3 🔴 Filas alternas *(ampliación)*
*Refuerza: CE 3.f*

Añade la clase `destacado` a las habilidades que ocupan **posiciones pares contando desde 0** (la primera, la tercera…). El operador `%` da el **resto de la división**: `i % 2` es 0 cuando `i` es par. Después, muestra en la Consola cada habilidad con `true` o `false` según tenga la clase.

Debe aparecer:

```text
HTML semántico -> true
Python -> false
Windows y Linux -> true
```

### Ejercicio 7.4 🔍 Auditoría: resaltar y ocultar
*Refuerza: CE 3.f*

Este script debería resaltar la presentación con un fondo amarillo y la clase `destacado`, y ocultar la lista de habilidades. Analízalo: **¿qué ocurre al abrir la página? ¿Qué problemas hay, aunque el navegador solo señale uno?** Ordénalos por gravedad y propón el código corregido.

```javascript
// Resalta la presentación y oculta la lista de habilidades.
const presentacion = document.querySelector('.presentacion');
presentacion.style.background-color = 'lightyellow';
presentacion.classList.add('.destacado');

const lista = document.querySelector('#habilidades');
lista.className = 'oculto';
console.log(presentacion.className);
console.log(lista.className);
```

---

# Soluciones

> Intenta cada ejercicio antes de mirar aquí. Una solución distinta de la tuya no es necesariamente incorrecta: compara el **resultado** (la salida del recuadro del ejercicio) y el **razonamiento**.

## Bloque 1

### Solución 1.1

```javascript
const ciclo = 'DAW';
let curso = 1;
console.log(`Estudias ${ciclo}, curso ${curso}`);
curso = curso + 1;
console.log(`Estudias ${ciclo}, curso ${curso}`);
console.log(typeof ciclo);
console.log(typeof curso);
```

La plantilla usa comillas invertidas; `curso` es `let` porque cambia y `ciclo` es `const` porque no. `typeof` devuelve `'string'` para el texto y `'number'` para el número.

### Solución 1.2

```javascript
const modulos = [
  { nombre: 'Programación', horas: 8 },
  { nombre: 'Bases de datos', horas: 6 },
  { nombre: 'Lenguajes de marcas', horas: 4 }
];

function totalHoras(lista) {
  let total = 0;
  for (const modulo of lista) {
    total += modulo.horas;
  }
  return total;
}

for (const modulo of modulos) {
  console.log(modulo.nombre + ': ' + modulo.horas + ' h');
}
console.log('Total: ' + totalHoras(modulos) + ' h');
```

`total += modulo.horas` acumula; el resultado se **devuelve** con `return` (no se muestra dentro de la función) para que se pueda reutilizar. El `18` no aparece en el código: se calcula.

### Solución 1.3

```javascript
function masLarga(textos) {
  let ganadora = textos[0];
  for (const texto of textos) {
    if (texto.length > ganadora.length) {
      ganadora = texto;
    }
  }
  return ganadora;
}

console.log(masLarga(['css', 'html', 'javascript', 'xml']));
console.log(masLarga(['uno']));
```

La variable `ganadora` empieza con el primer texto; solo se sustituye si otro es **estrictamente más largo** (`>`), así que en un empate se conserva el primero. Con `>=` se devolvería el último de los empatados.

### Solución 1.4 (auditoría)

**Qué pretende el código:** `media` suma las notas y divide por cuántas hay; `aprueba` clasifica la media en «Aprobado justo», «Aprobado» o «Suspenso».

**Qué hace en realidad (resultado de ejecutarlo):**

```text
Media: NaN
Suspenso
```

**Hallazgos, de más a menos grave:**

1. **Crítico: fallo de límite en el bucle de `media`.** `i <= lista.length` hace una vuelta de más: con 5 notas, `i` llega a 5, y `lista[5]` no existe (`undefined`). Sumar `undefined` a un número da `NaN` («no es un número»), y todo lo que depende de él queda roto: la media sale `NaN`. Por ser un cálculo que produce un resultado falso **sin dar ningún error**, es el fallo más peligroso. Corrección: `i < lista.length`, o mejor, un `for...of` que no necesita índice.
2. **Crítico (consecuencia del anterior): la decisión final es incorrecta.** `aprueba(NaN)` devuelve `'Suspenso'`, porque `NaN > 5` es falso. Con las notas de la lista la media real es 6 y el alumno **aprueba**, pero el programa dice que suspende. Un fallo silencioso que perjudica a una persona.
3. **Importante: `m == '5'`.** Compara un número con el texto `'5'` usando `==`, que convierte tipos. Funciona por casualidad. Debe ser `m === 5`, sin comillas y con `===`.
4. **Menor: uso de `var`.** No es un error aquí, pero `var` es la forma antigua y tiene comportamientos sorprendentes; hay que usar `const` (para `notas`, `m`) y `let` (para `suma`, `i`).
5. **Menor (criterio, no fallo):** un `for...of` es más claro que un `for` con índice cuando no se necesita el índice.

**Código corregido** y su salida:

```javascript
// Calcula la media de una lista de notas y dice si el alumno aprueba.
const notas = [4, 7, 9, 3, 7];

function media(lista) {
  let suma = 0;
  for (const nota of lista) {
    suma += nota;
  }
  return suma / lista.length;
}

function aprueba(m) {
  if (m === 5) {
    return 'Aprobado justo';
  }
  if (m > 5) {
    return 'Aprobado';
  }
  return 'Suspenso';
}

const m = media(notas);
console.log('Media: ' + m);
console.log(aprueba(m));
```

```text
Media: 6
Aprobado
```

> Calibración: los puntos 4 y 5 son mejoras de estilo, no defectos que cambien el resultado; el punto 3 funciona hoy pero es una trampa. Distinguir qué es un fallo real y qué una preferencia es parte de una buena auditoría.

## Bloque 2

### Solución 2.1

```javascript
function esMayorDeEdad(edad) {
  if (edad >= 18) {
    return true;
  } else {
    return false;
  }
}

console.log(esMayorDeEdad(17));
console.log(esMayorDeEdad(18));
console.log(esMayorDeEdad(40));
```

La comparación `edad >= 18` ya es `true` o `false`; una versión más corta es `return edad >= 18;`. Los dos son correctos.

### Solución 2.2

```javascript
const notas = [4, 7, 9, 3, 7];
let aprobadas = 0;
let suma = 0;

for (const nota of notas) {
  suma += nota;
  if (nota >= 5) {
    aprobadas += 1;
  }
}

console.log('Aprobadas: ' + aprobadas + ' de ' + notas.length);
console.log('Media: ' + suma / notas.length);
```

Un solo bucle recorre la lista y hace dos cosas: acumula con `suma += nota` y cuenta las aprobadas dentro de un `if`. La media se calcula **después** del bucle.

### Solución 2.3

```javascript
function invertir(lista) {
  const resultado = [];
  for (const valor of lista) {
    resultado.unshift(valor);
  }
  return resultado;
}

console.log(invertir(['a', 'b', 'c', 'd']).join(' '));
console.log(invertir([1, 2, 3]).join(' '));
```

`unshift` coloca cada valor al principio de la lista nueva, así que el último en entrar acaba el primero. La lista original no se toca porque se trabaja sobre `resultado`.

### Solución 2.4 (auditoría)

**Qué hace en realidad:**

```text
9.5: Aprobado
6: Aprobado
10: Aprobado
4: Suspenso
Sobresalientes: 0
```

**Hallazgos, de más a menos grave:**

1. **Crítico: el orden de las condiciones.** Se pregunta primero `nota >= 5`, y **todo sobresaliente (9 o más) también es mayor o igual que 5**, así que la rama `else if (nota >= 9)` **nunca se ejecuta**: es código inalcanzable. Resultado: el 9,5 y el 10 salen como «Aprobado» y el contador de sobresalientes queda en 0. Regla general: en una cadena `if / else if`, **las condiciones más restrictivas van primero**. Corrección: comprobar `nota >= 9` antes que `nota >= 5`.
2. **Menor:** el código no tiene más fallos; los nombres y la estructura son correctos.

Fíjate en que el programa **no da ningún error**: solo muestra un resultado erróneo. Por eso en una auditoría hay que razonar con los datos de ejemplo, no confiar en que «se ejecuta».

**Código corregido** y su salida:

```javascript
// Clasifica las notas de una lista y cuenta cuántas son sobresalientes.
const notas = [9.5, 6, 10, 4];
let sobresalientes = 0;

for (const nota of notas) {
  let categoria;
  if (nota >= 9) {
    categoria = 'Sobresaliente';
    sobresalientes += 1;
  } else if (nota >= 5) {
    categoria = 'Aprobado';
  } else {
    categoria = 'Suspenso';
  }
  console.log(nota + ': ' + categoria);
}
console.log('Sobresalientes: ' + sobresalientes);
```

```text
9.5: Sobresaliente
6: Aprobado
10: Sobresaliente
4: Suspenso
Sobresalientes: 2
```

## Bloque 3

### Solución 3.1

```javascript
console.log(document.querySelector('h2').textContent);
console.log(document.querySelector('footer a').getAttribute('href'));
console.log(document.querySelectorAll('nav li').length);
```

### Solución 3.2

```javascript
const habilidades = document.querySelectorAll('#habilidades li');
for (let i = 0; i < habilidades.length; i++) {
  const texto = habilidades[i].textContent;
  console.log((i + 1) + '. ' + texto + ' (' + texto.length + ' letras)');
}
```

El índice `i` empieza en 0, así que se muestra `i + 1`. `texto.length` es el número de letras (incluye espacios).

### Solución 3.3

```javascript
function textoDe(selector) {
  const elemento = document.querySelector(selector);
  if (elemento) {
    return elemento.textContent;
  } else {
    return 'No encontrado';
  }
}

console.log(textoDe('h1'));
console.log(textoDe('.no-existe'));
console.log(textoDe('footer small'));
```

Se comprueba `if (elemento)`: `null` cuenta como falso, así que solo se lee `textContent` si el elemento existe.

### Solución 3.4 (auditoría)

**Qué hace en realidad (se ejecuta sin error):**

```text
Enlaces en el menú: undefined
Contenido: null
Presentación: undefined
```

**Hallazgos, de más a menos grave.** Los tres tienen la misma gravedad en cuanto al efecto (el script **miente sin avisar**); se ordenan por el orden en que aparecen en el código:

1. **Línea 2: `querySelector` donde se necesita `querySelectorAll`.** `querySelector('nav a')` devuelve **un solo elemento** (el primero), y un elemento no tiene `length`: sale `undefined` en vez de 3. Corrección: `querySelectorAll('nav a')`, que devuelve la lista, y esa sí tiene `length`.
2. **Línea 5: `getElementById('#contenido')` con almohadilla.** `getElementById` no lleva `#` (busca un identificador literal, y no hay ninguno llamado `#contenido`), así que devuelve `null`. Corrección: `getElementById('contenido')` o `querySelector('#contenido')`.
3. **Línea 8: `querySelectorAll('.presentacion').textContent`.** Una lista no tiene `textContent` propio, sale `undefined`. Corrección: `querySelector('.presentacion')`, que devuelve el elemento.

Hallazgo transversal: **ninguna línea comprueba el resultado de la selección**. Un `console.log` del valor intermedio (o un `if (elemento)`) lo habría delatado.

**Código corregido** y su salida:

```javascript
// Muestra cuántos enlaces hay en el menú y el texto de la presentación.
const enlaces = document.querySelectorAll('nav a');
console.log('Enlaces en el menú: ' + enlaces.length);

const contenido = document.getElementById('contenido');
console.log('Contenido: ' + contenido.tagName);

const presentacion = document.querySelector('.presentacion');
console.log('Presentación: ' + presentacion.textContent);
```

```text
Enlaces en el menú: 3
Contenido: MAIN
Presentación: Estudiante de Desarrollo de Aplicaciones Web. Aquí reúno lo que voy aprendiendo.
```

## Bloque 4

### Solución 4.1

```javascript
document.querySelector('h1').textContent = 'Portfolio de Ana';
document.title = 'Portfolio de Ana';
console.log(document.querySelector('h1').textContent);
console.log(document.title);
```

### Solución 4.2

```javascript
for (const enlace of document.querySelectorAll('nav a')) {
  enlace.setAttribute('title', 'Ir a ' + enlace.textContent);
}
for (const enlace of document.querySelectorAll('nav a')) {
  console.log(enlace.getAttribute('title'));
}
```

Se necesitan dos bucles porque primero se escribe el atributo y después se lee; con uno solo también funciona (puedes mostrar el valor justo después de ponerlo).

### Solución 4.3

```javascript
for (const habilidad of document.querySelectorAll('#habilidades li')) {
  habilidad.textContent = habilidad.textContent.toUpperCase() + ' ✔';
}
for (const habilidad of document.querySelectorAll('#habilidades li')) {
  console.log(habilidad.textContent);
}
```

`habilidad.textContent.toUpperCase()` lee el texto, lo convierte y el resultado se asigna de nuevo. El `✔` se concatena con `+`.

### Solución 4.4 (auditoría)

**Qué hace en realidad:**

```text
Enlaces dentro del mensaje: 1
ERROR: titulo.textContent is not a function
ERROR: Uncaught [TypeError: titulo.textContent is not a function]
```

**Hallazgos, de más a menos grave:**

1. **Crítico (seguridad): `innerHTML` con un texto que viene de fuera.** El comentario contiene una etiqueta `a` con un enlace; al asignarlo con `innerHTML` el navegador lo **interpreta como HTML y crea un enlace real** en la página (la Consola muestra «Enlaces dentro del mensaje: 1»). Un visitante podría insertar enlaces falsos, imágenes o incluso código. Es el ataque XSS. Corrección: `mensaje.textContent = comentario;`, que muestra el comentario como texto, con sus símbolos `<` y `>`.
2. **Importante: `titulo.textContent()` con paréntesis.** `textContent` es una **propiedad**, no una función; con paréntesis da `TypeError: titulo.textContent is not a function` y **el script se detiene en esa línea** (lo que haya después no se ejecutaría). Corrección: `titulo.textContent`.
3. **Menor:** el comentario se mezcla con el resto del código en una sola constante; en un programa real vendría de un formulario o de datos externos. No es un fallo del ejercicio.

**Código corregido** y su salida (ahora el mensaje no contiene ningún enlace, porque el texto se muestra tal cual):

```javascript
// Muestra el último comentario recibido en la página.
const comentario = '<strong>Gana un premio</strong>, pulsa <a href="http://sorteo.invalid">aquí</a>';
const mensaje = document.querySelector('#mensaje');
mensaje.textContent = comentario;
console.log('Enlaces dentro del mensaje: ' + mensaje.querySelectorAll('a').length);

document.title = 'Comentario recibido';
const titulo = document.querySelector('h1');
console.log(titulo.textContent);
```

```text
Enlaces dentro del mensaje: 0
Ana Martín
```

## Bloque 5

### Solución 5.1

```javascript
const boton = document.querySelector('#saludar');
const mensaje = document.querySelector('#mensaje');

function saludar() {
  mensaje.textContent = '¡Hola, mundo!';
}

boton.addEventListener('click', saludar);
```

La función se pasa **sin paréntesis** a `addEventListener`.

### Solución 5.2

```javascript
const boton = document.querySelector('#saludar');
const lista = document.querySelector('#habilidades');
let contador = 0;

function anadir() {
  contador = contador + 1;
  const nueva = document.createElement('li');
  nueva.textContent = 'Habilidad ' + contador;
  lista.append(nueva);
}

boton.addEventListener('click', anadir);
```

`contador` está fuera de la función: si estuviera dentro, valdría 0 en cada pulsación y todos los elementos se llamarían «Habilidad 1». Se crea, se rellena y **después se coloca** con `append`.

### Solución 5.3

```javascript
const proyectos = [
  { titulo: 'Portfolio', url: 'index.html' },
  { titulo: 'Blog', url: 'blog.html' },
  { titulo: 'Tienda', url: 'tienda.html' }
];

const lista = document.createElement('ul');
for (const proyecto of proyectos) {
  const item = document.createElement('li');
  const enlace = document.createElement('a');
  enlace.textContent = proyecto.titulo;
  enlace.setAttribute('href', proyecto.url);
  item.append(enlace);
  lista.append(item);
}

document.querySelector('#saludar').before(lista);
console.log(lista.outerHTML);
```

Se crean los tres `li` con su `a` dentro de un bucle, se montan en la lista **antes** de colocarla, y la lista se coloca una sola vez con `before`.

### Solución 5.4 (auditoría)

**Qué hace en realidad:** al cargar la página, la Consola muestra «Elemento creado» **antes** de que nadie pulse nada, y luego «Escuchando el botón». Al pulsar el botón, no ocurre nada: la lista sigue teniendo 3 elementos.

```text
Elemento creado
Escuchando el botón
```

**Hallazgos, de más a menos grave:**

1. **Crítico: `addEventListener('click', nueva())` con paréntesis.** La función `nueva` se **ejecuta en el momento de cargar la página** (por eso aparece «Elemento creado» sin pulsar nada), y lo que se registra como manejador es **lo que devuelve** `nueva`, que como no tiene `return` es `undefined`. Es decir, el botón queda **sin manejador**. Corrección: pasar la función **sin paréntesis**, `nueva`.
2. **Crítico: el elemento se crea pero no se coloca.** Dentro de `nueva` se hace `createElement` y `textContent`, pero **falta `lista.append(li)`**. Aunque el manejador se registrara bien, el `li` quedaría solo en memoria y no se vería. (La variable `lista` está declarada y no se usa: es la pista.)
3. **Menor:** el comentario de la primera línea dice lo que se pretende; el mensaje «Elemento creado» engaña, porque se muestra aunque el elemento no llegue a la página. Para depurar conviene mostrar el resultado real (por ejemplo, el nuevo `length`).

**Código corregido** (al cargar solo sale «Escuchando el botón»; al pulsar sale «Elemento creado» y la lista pasa a 4):

```javascript
// Cada vez que se pulsa el botón, añade una habilidad a la lista.
const boton = document.querySelector('#saludar');
const lista = document.querySelector('#habilidades');

function nueva() {
  const li = document.createElement('li');
  li.textContent = 'Habilidad nueva';
  lista.append(li);
  console.log('Elemento creado');
}

boton.addEventListener('click', nueva);
console.log('Escuchando el botón');
```

```text
Escuchando el botón
Elemento creado
```

## Bloque 6

### Solución 6.1

```javascript
document.querySelector('#mas-info').remove();
console.log(document.querySelector('#mas-info'));
```

### Solución 6.2

```javascript
for (const enlace of document.querySelectorAll('nav a')) {
  if (enlace.getAttribute('aria-current') !== 'page') {
    enlace.parentElement.remove();
  }
}
console.log(document.querySelectorAll('nav li').length);
console.log(document.querySelector('nav li').textContent);
```

Se quita el `li` (el padre del enlace), no el enlace: si solo se quitara el enlace, el `li` quedaría vacío dentro del menú.

### Solución 6.3

```javascript
const boton = document.querySelector('#saludar');
const lista = document.querySelector('#habilidades');
const mensaje = document.querySelector('#mensaje');

function borrarUltima() {
  if (lista.children.length > 0) {
    lista.lastElementChild.remove();
  }
  if (lista.children.length === 0) {
    mensaje.textContent = 'No quedan habilidades';
  }
}

boton.addEventListener('click', borrarUltima);
```

Primero se comprueba que quede algún elemento antes de quitar: así, pulsar con la lista vacía no provoca error. El mensaje se escribe cuando, tras quitar, la lista queda vacía; con la lista ya vacía se repite el mismo texto, sin problema.

### Solución 6.4 (auditoría)

**Qué hace en realidad:**

```text
Quedan: 1
```

**Hallazgos, de más a menos grave:**

1. **Crítico: el script no consigue su objetivo y no da error.** Quedan elementos. La razón: `lista.children` **se actualiza sola** cada vez que quitas un elemento (a diferencia de la lista de `querySelectorAll`, que es una fotografía), y el bucle avanza con un índice fijo. Seguimiento, vuelta a vuelta, con los tres elementos `A`, `B`, `C`:

| Vuelta | `i` | `children.length` antes | Qué se quita | Queda |
|---|---|---|---|---|
| 1 | 0 | 3 | `children[0]` = A | B, C |
| 2 | 1 | 2 | `children[1]` = C | B |
| (fin) | 2 | 1 | `2 < 1` es falso: el bucle termina | B |

   Cada eliminación **desplaza** a los elementos restantes, y el índice avanza igualmente, así que se **salta uno**.
2. **Menor:** el comentario del código dice que vacía la lista, y es lo que pretende; no hay otros fallos.

**Dos formas de corregirlo:** (a) la más simple y la que se prefiere, `lista.replaceChildren();`, que vacía de una vez sin bucle; (b) recorrer con `querySelectorAll`, cuya lista es fija, y quitar cada elemento con `remove()` (`for (const li of lista.querySelectorAll('li')) { li.remove(); }`). Se prefiere (a) porque no tiene bucle ni índices que puedan fallar.

**Código corregido** y su salida:

```javascript
// Vacía la lista de habilidades quitando cada elemento.
const lista = document.querySelector('#habilidades');
lista.replaceChildren();
console.log('Quedan: ' + lista.children.length);
```

```text
Quedan: 0
```

## Bloque 7

### Solución 7.1

```javascript
const titulo = document.querySelector('h1');
titulo.classList.add('destacado');
console.log(titulo.className);
```

### Solución 7.2

```javascript
const boton = document.querySelector('#tema');
const presentacion = document.querySelector('.presentacion');

boton.textContent = 'Resaltar';

function alternar() {
  const puesta = presentacion.classList.toggle('destacado');
  if (puesta) {
    boton.textContent = 'Quitar resaltado';
  } else {
    boton.textContent = 'Resaltar';
  }
}

boton.addEventListener('click', alternar);
```

Se guarda en `puesta` lo que devuelve `toggle` (`true` si la clase quedó puesta) y se usa en el `if` para decidir el texto del botón.

### Solución 7.3

```javascript
const habilidades = document.querySelectorAll('#habilidades li');
for (let i = 0; i < habilidades.length; i++) {
  if (i % 2 === 0) {
    habilidades[i].classList.add('destacado');
  }
}
for (const habilidad of habilidades) {
  console.log(habilidad.textContent + ' -> ' + habilidad.classList.contains('destacado'));
}
```

`i % 2 === 0` es verdadero para las posiciones 0 y 2 (la primera y la tercera). La segunda, en la posición 1, no lleva la clase.

### Solución 7.4 (auditoría)

**Qué hace en realidad:** nada. **El script entero no llega a ejecutarse**, y la Consola muestra solo el primer problema que el navegador detecta:

```text
ERROR: Invalid left-hand side in assignment
ERROR: Uncaught [SyntaxError: Invalid left-hand side in assignment]
```

**Hallazgos, de más a menos grave:**

1. **Crítico: `presentacion.style.background-color = ...`.** El guion se interpreta como una **resta** (`style.background` menos `color`), y asignar algo a una resta no tiene sentido: es un `SyntaxError`, y **por ser un error de sintaxis ninguna línea del script se ejecuta**. Corrección: la propiedad se escribe en camelCase, `style.backgroundColor`. Pero atención: mejor aún, **no escribir el color en `style`**, sino con una clase (siguiente punto).
2. **Importante: `classList.add('.destacado')` con punto.** En `classList` se escribe el **nombre** de la clase, sin el punto. Con punto, se añadiría una clase llamada literalmente «.destacado» y la regla de la hoja de estilo no se aplicaría. Corrección: `classList.add('destacado')`. Es además redundante poner el fondo con `style` y con la clase a la vez.
3. **Importante: `lista.className = 'oculto'`.** Asignar a `className` **sustituye todas las clases** que tuviera el elemento por esa. Aquí la lista no tenía otras, pero es una trampa: si las tuviera, las perdería. Corrección: `classList.add('oculto')`, que añade sin tocar las demás.

**Código corregido** y su salida:

```javascript
// Resalta la presentación y oculta la lista de habilidades.
const presentacion = document.querySelector('.presentacion');
presentacion.classList.add('destacado');

const lista = document.querySelector('#habilidades');
lista.classList.add('oculto');
console.log(presentacion.className);
console.log(lista.className);
```

```text
presentacion destacado
oculto
```
