# UD4 — Scripting de cliente: manipular documentos web con JavaScript

**0373 · Lenguajes de Marcas y SGI** · Apuntes de la unidad · RA3 (3.a-3.f) · 1º DAW · Curso 2026-27

---

## Introducción

Hasta ahora has escrito páginas que se ven y se leen, pero que no hacen nada por sí solas: el contenido lo decide el HTML, el aspecto lo decide el CSS y, una vez cargada, la página queda quieta. En esta unidad aprendes el tercer ingrediente de la web: un **lenguaje de programación que se ejecuta dentro del navegador y puede cambiar la página mientras la persona la está viendo**. Ese lenguaje es **JavaScript**. Con él puedes elegir un elemento, leer o cambiar su texto y sus atributos, crear elementos nuevos, borrar otros, cambiar su aspecto y reaccionar cuando la persona pulsa un botón.

Estos apuntes están escritos para que puedas estudiar la unidad por tu cuenta, sin haber asistido a clase. Cada apartado define los términos que usa, explica el porqué de las decisiones y trae ejemplos completos que puedes copiar, abrir en el navegador y comprobar. **Las salidas que aparecen en los apuntes son las que produce el código tal como está escrito**: están obtenidas ejecutándolo, no supuestas. Los ejemplos se han ejecutado con Node.js 22 y con jsdom (una simulación de navegador); la apariencia exacta de la Consola de tu navegador puede variar un poco (colores, flechas, el prefijo «Uncaught» de los errores), pero los textos son los mismos.

La unidad se organiza en nueve apartados:

- **Apartado 1:** JavaScript en el navegador: qué es un script de cliente, qué lenguajes hay y dónde se escribe (CE 3.a).
- **Apartado 2:** Sintaxis básica: variables, tipos, listas, objetos y funciones (CE 3.b).
- **Apartado 3:** Decisiones y bucles (CE 3.b).
- **Apartado 4:** El DOM y cómo seleccionar elementos (CE 3.c).
- **Apartado 5:** Leer y modificar el contenido y los atributos (CE 3.d).
- **Apartado 6:** Eventos y creación de elementos (CE 3.d).
- **Apartado 7:** Eliminar elementos (CE 3.e).
- **Apartado 8:** Modificar los estilos (CE 3.f).
- **Apartado 9:** Cuando algo falla: leer los errores de la Consola.

### Qué necesitas saber antes de empezar

- De la **UD2**: la estructura de un documento HTML (`head`, `body`, `header`, `nav`, `main`, `footer`), los atributos `class`, `id` y `href`, y las rutas relativas.
- De la **UD3**: los selectores de CSS (de elemento, de clase con punto, de identificador con almohadilla, descendiente y de atributo), porque se reutilizan tal cual para elegir elementos desde JavaScript. Y la idea de «cascada»: si no la recuerdas, no importa para esta unidad.
- Un editor de código (VS Code) y un navegador con herramientas de desarrollo (Chrome, Edge o Firefox).

### La página sobre la que se trabaja

Todos los ejemplos parten de la misma página: la de inicio del portfolio de Ana Martín, el mismo que usaste en la unidad anterior, con **cuatro añadidos** para poder practicar: un `id="contenido"` en `main`, un `id="mas-info"` en el párrafo del enlace «Más sobre mí», una sección «Qué sé hacer» con una lista de tres habilidades (`id="habilidades"`) y dos botones con un párrafo vacío debajo (`id="mensaje"`). Además enlaza un archivo de JavaScript con una etiqueta `script`, que es la novedad de la unidad y se explica en el apartado 1.4.

La carpeta de partida tiene este aspecto. El archivo `js/principal.js` es el que vas a escribir en cada ejemplo.

```plaintext
portfolio/
├── index.html
├── css/
│   └── estilos.css
└── js/
    └── principal.js     ← aquí escribirás los ejemplos
```

`index.html` (la página de trabajo, la misma para todos los ejemplos):

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Inicio · Portfolio de Ana Martín</title>
  <link rel="stylesheet" href="css/estilos.css">
  <script src="js/principal.js" defer></script>
</head>
<body>
  <header>
    <p>Ana Martín · Desarrolladora web</p>
    <nav aria-label="Principal">
      <ul>
        <li><a href="index.html" aria-current="page">Inicio</a></li>
        <li><a href="sobre-mi.html">Sobre mí</a></li>
        <li><a href="contacto.html">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <main id="contenido">
    <h1>Ana Martín</h1>
    <p class="presentacion">Estudiante de Desarrollo de Aplicaciones Web. Aquí reúno lo que voy aprendiendo.</p>
    <p id="mas-info"><a href="sobre-mi.html">Más sobre mí</a></p>

    <section>
      <h2>Qué sé hacer</h2>
      <ul id="habilidades">
        <li>HTML semántico</li>
        <li>Python</li>
        <li>Windows y Linux</li>
      </ul>
    </section>

    <button type="button" id="saludar">Saludar</button>
    <button type="button" id="tema">Cambiar tema</button>
    <p id="mensaje"></p>
  </main>

  <footer>
    <p><small>© 2026 Ana Martín</small> · <a href="mailto:ana.martin@example.com">ana.martin@example.com</a></p>
  </footer>
</body>
</html>
```

`css/estilos.css` (solo tres clases, que se usan en el apartado 8):

```css
.destacado {
  background-color: #fff3b0;
}

.oculto {
  display: none;
}

.oscuro {
  background-color: #222222;
  color: #eeeeee;
}
```

Cuando un ejemplo diga «`js/principal.js`», es el contenido que debes escribir en ese archivo, sustituyendo el anterior.

### Convenciones

Los fragmentos de código van con su lenguaje indicado (`html`, `css`, `javascript`). Lo que aparece en la Consola del navegador como resultado va en un recuadro marcado como «salida», justo debajo del código que lo produce. Los recuadros con título destacan alternativas, errores frecuentes, notas técnicas y preguntas para que compruebes lo que has entendido.

## Índice

1. JavaScript en el navegador
2. Sintaxis básica: variables, tipos, listas, objetos y funciones
3. Decisiones y bucles
4. El DOM y cómo seleccionar elementos
5. Leer y modificar contenido y atributos
6. Eventos y creación de elementos
7. Eliminar elementos
8. Modificar los estilos
9. Cuando algo falla: leer los errores
10. Glosario
11. Referencias y recursos

---

## 1. JavaScript en el navegador

### 1.1 Qué es un script de cliente

Un **script** es un programa corto que no funciona por sí solo, sino que acompaña a un documento y lo manipula. La pregunta importante es **quién lo ejecuta**:

- Si lo ejecuta **el navegador**, en el ordenador de la persona que visita la página, se llama **script de cliente**. El *cliente* es el programa que pide la página: tu navegador.
- Si lo ejecuta **una máquina remota** antes de enviar la página, se llama **script de servidor**. El *servidor* es la máquina que guarda el sitio y responde a las peticiones.

En esta unidad solo trabajas con scripts de cliente. Que el programa se ejecute en el navegador de quien visita la página tiene tres consecuencias que conviene entender desde el principio, porque explican muchas decisiones posteriores:

1. **El código viaja entero hasta el visitante.** Cualquiera puede leerlo con las herramientas de desarrollo del navegador. Por eso **nunca se escribe en un script de cliente una contraseña, una clave de acceso o un dato que no deba ver todo el mundo**. Es el mismo principio que con los formularios: lo que pasa por el navegador no es secreto.
2. **La reacción es inmediata.** Para cambiar algo en pantalla no hace falta viajar hasta el servidor y volver: el cambio ocurre en el propio navegador.
3. **Dependes del navegador de cada persona.** No controlas qué navegador usa, ni si es nuevo o viejo, y no todos entienden las mismas funciones del lenguaje (apartado 1.6).

### 1.2 JavaScript y ECMAScript

El lenguaje de script de cliente de la web es **JavaScript**. Lo creó Brendan Eich en Netscape en 1995: según las fuentes consultadas, escribió el primer prototipo en unos diez días de mayo de ese año, se llamó primero Mocha, luego LiveScript, y recibió el nombre de JavaScript en diciembre de 1995, cuando Netscape y Sun Microsystems lo anunciaron. El nombre fue una decisión de marketing, porque Java estaba de moda: **JavaScript y Java son lenguajes distintos** y no tienen relación técnica.

Cuando otros navegadores copiaron el lenguaje (Microsoft hizo el suyo, llamado JScript), cada navegador lo entendía de forma ligeramente distinta. Para evitarlo, el lenguaje se llevó a un organismo de estandarización, **Ecma International**, que publicó una norma: la **ECMA-262**, cuyo nombre técnico es **ECMAScript**. Es la misma idea que ya conoces con HTML y XML: hay una **norma** y varios programas que la **implementan**.

La distinción es esta:

| Nombre | Qué es |
|---|---|
| **ECMAScript** | La norma (ECMA-262): define cómo es el lenguaje |
| **JavaScript** | El nombre con que todo el mundo conoce al lenguaje; lo que ejecutan los navegadores |
| **Motor de JavaScript** | El programa que dentro del navegador lee y ejecuta el código: V8 en Chrome y Edge, SpiderMonkey en Firefox, JavaScriptCore en Safari |

El lenguaje no es exclusivo del navegador. **Node.js** es un programa que usa el motor V8 para ejecutar JavaScript fuera del navegador (por ejemplo, en un servidor o en la terminal). JavaScript no es «de cliente» por naturaleza: nosotros lo usamos del lado cliente.

**Versiones.** La primera edición de ECMAScript es de junio de 1997. La quinta es de diciembre de 2009. La cuarta no llegó a publicarse: se abandonó. La sexta, de junio de 2015 (ECMAScript 2015), supuso un salto enorme: trajo `let` y `const`, las funciones flecha, las clases y los módulos; es el lenguaje que se escribe hoy y el de esta unidad. Desde entonces se publica una edición nueva **cada año, en junio**, y se nombra con el año. La última, **ECMAScript 2026**, es la edición 17 y se aprobó el 30 de junio de 2026. Las novedades de cada edición son pequeñas; lo que importa en la práctica es saber si el navegador de tus visitantes entiende una función concreta (apartado 1.6).

### 1.3 Otros lenguajes en el navegador

JavaScript no fue el único intento, pero hoy es el único lenguaje que los navegadores ejecutan de forma nativa para programar la página. Conviene conocer el resto por su nombre, porque el criterio 3.a pide clasificar los lenguajes de script de cliente:

| Lenguaje | Qué es | Estado hoy |
|---|---|---|
| JavaScript (ECMAScript) | Lenguaje de script de la web; norma ECMA-262 | Vigente; una edición nueva cada año |
| TypeScript | JavaScript con tipos de datos añadidos; se convierte a JavaScript antes de publicarlo | Vigente; el navegador solo ejecuta JavaScript |
| WebAssembly | Formato binario al que se compilan otros lenguajes (C, Rust…) | Vigente; complementa a JavaScript, no lo sustituye |
| JScript y VBScript | Versiones de Microsoft para Internet Explorer | Desaparecieron con ese navegador |
| ActionScript (Flash) | Lenguaje de las animaciones Flash | Adobe dejó de dar soporte a Flash Player el 31 de diciembre de 2020 |

Los **applets de Java** (programas incrustados mediante un complemento del navegador) corrieron la misma suerte que Flash: los navegadores actuales ya no ejecutan complementos de ese tipo.

> **Error frecuente:** pensar que «JavaScript es una versión de Java» o que un script de cliente puede guardar una contraseña «porque está en mi página». Las dos ideas son falsas: son lenguajes distintos y el código de cliente lo puede leer cualquiera.

### 1.4 Dónde se escribe un script: la etiqueta `script`

Con CSS ya viste que hay varias formas de aplicar estilos y que la buena es una hoja externa. Con JavaScript pasa lo mismo: la forma recomendada es escribir el código en un **archivo aparte** (con extensión `.js`, normalmente en una carpeta `js`) y enlazarlo desde el HTML con la etiqueta `<script>`.

Esa etiqueta tiene dos atributos que debes conocer:

- **`src`** (de *source*, «origen»): la ruta del archivo, relativa a la página, igual que el `href` de la etiqueta `link` de CSS.
- **`defer`** (en inglés, «aplazar»): una orden al navegador de **descargar el archivo ya, pero ejecutarlo cuando haya terminado de leer todo el HTML**.

En la página de trabajo ya está escrita en el `head`:

```html
<script src="js/principal.js" defer></script>
```

**Por qué importa `defer`.** El navegador lee la página de arriba abajo, y construye los elementos conforme los lee. Si se encuentra un script sin `defer`, **deja de leer, descarga el script, lo ejecuta, y solo entonces sigue leyendo**. Eso es un problema, porque a partir del apartado 4 tus scripts van a buscar elementos de la página, y **un elemento que el navegador todavía no ha leído no existe** para el script. Con `defer`, cuando el script se ejecuta, la página entera ya está construida.

Se ve claramente con tres scripts en distintos sitios. Imagina una página con estas tres etiquetas, cada una enlazando un archivo que escribe un mensaje numerado en la Consola:

```html
<head>
  <script src="js/uno_head.js"></script>              <!-- sin defer -->
  <script src="js/dos_head_defer.js" defer></script>  <!-- con defer -->
</head>
<body>
  ...
  <script src="js/tres_final_body.js"></script>       <!-- al final del body -->
</body>
```

El orden en que se ejecutan es: primero el 1 (el navegador lo encuentra primero y se detiene a ejecutarlo), después el 3 (está al final del documento, y se ejecuta al llegar a él) y por último el 2 (`defer` espera a que todo el documento esté leído). Antes de que existiera `defer`, el problema se resolvía poniendo el script **al final del `body`**: verás esa costumbre en muchos materiales antiguos, y funciona, pero hoy se escribe en el `head` con `defer`, que es más claro y permite descargar el archivo mientras se lee el resto de la página.

> **Alternativa y criterio.** Existen otras dos formas de escribir JavaScript en un documento: dentro de la propia etiqueta `<script>` (sin `src`) y dentro de atributos como `onclick="..."`. Se desaconsejan por el mismo motivo que el CSS en el atributo `style`: mezclan comportamiento y contenido, no se reutilizan y son difíciles de mantener. Un archivo externo con `defer` es lo que se usa en esta unidad.

> **Error frecuente.** Olvidar `defer` (el script falla en cuanto busca un elemento) y escribir mal la ruta de `src` (el navegador no avisa en la página: lo verás como un error de archivo no encontrado en las herramientas de desarrollo, y tu script no se ejecutará).

### 1.5 La Consola y `console.log`

Las **herramientas de desarrollo** del navegador (se abren con la tecla F12) tienen una pestaña llamada **Consola**, donde el navegador muestra los mensajes que escriben los scripts y también los errores. Para escribir un mensaje en la Consola desde tu código se usa `console.log(...)`, y entre los paréntesis se pone lo que quieres mostrar. Es la forma principal de ver qué hace un programa mientras lo escribes.

Cada instrucción de JavaScript se termina con un punto y coma (`;`). Todo lo que va detrás de dos barras (`//`) hasta el final de la línea es un **comentario**: el navegador lo ignora y sirve para explicar el código.

Prueba el primer script. Escribe en `js/principal.js`:

```javascript
// Mi primer script.
console.log('Hola desde JavaScript');
console.log('Somos ' + 4 + ' personas en Lenguajes de marcas');
```

Abre la página y mira la Consola:

```text
Hola desde JavaScript
Somos 4 personas en Lenguajes de marcas
```

### 1.6 Compatibilidad entre navegadores

No todos los navegadores incorporan a la vez cada novedad del lenguaje, y no todas las personas usan la última versión. Para saber si una función concreta es segura de usar, **no se mira la edición de ECMAScript, se mira una tabla de compatibilidad**. Las dos fuentes que usan los profesionales son la documentación de MDN (cada página de función incluye su tabla de compatibilidad) y el sitio caniuse.com. Las funciones que se usan en esta unidad son de uso corriente; ante la duda con cualquiera de ellas, consulta su tabla de compatibilidad en MDN.

> **Nota técnica.** TypeScript no lo entiende ningún navegador: el código se escribe en TypeScript y se *transpila* (se convierte automáticamente) a JavaScript antes de publicarlo. Al navegador siempre le llega JavaScript.

### Comprueba lo que has entendido

1. ¿Quién ejecuta un script de cliente y quién uno de servidor?
   *El de cliente lo ejecuta el navegador de la persona que visita la página; el de servidor, una máquina remota antes de enviar la página.*
2. ¿Por qué no se debe guardar una contraseña en un script de cliente?
   *Porque el código viaja entero hasta el navegador y cualquiera puede leerlo con las herramientas de desarrollo.*
3. ¿Qué diferencia hay entre JavaScript y ECMAScript?
   *ECMAScript es la norma (ECMA-262) que define el lenguaje; JavaScript es el nombre con que se conoce el lenguaje y lo que implementan los navegadores.*
4. ¿Qué hace `defer` y qué pasa si lo olvidas?
   *Hace que el script se descargue ya pero se ejecute cuando el navegador ha leído todo el HTML. Sin él, un script en el `head` se ejecuta antes de que existan los elementos de la página y no podrá encontrarlos.*

---

## 2. Sintaxis básica: variables, tipos, listas, objetos y funciones

Este apartado reúne las reglas mínimas del lenguaje. Los ejemplos no tocan la página todavía: escribe cada uno en `js/principal.js` y mira el resultado en la Consola.

### 2.1 Variables: `const` y `let`

Una **variable** es un nombre al que se asocia un valor para poder usarlo después. Se **declara** con una palabra clave:

- **`const`** para un valor que **no se va a reasignar**.
- **`let`** para un valor que **sí va a cambiar**.

Existe una tercera, `var`, que es la forma antigua. Verás `var` en materiales anteriores a 2015, pero tiene comportamientos que provocan errores difíciles de ver (por ejemplo, no respeta los bloques de código) y **no se usa en esta unidad**. Como regla práctica: empieza siempre con `const` y cambia a `let` solo si el valor tiene que cambiar.

### 2.2 Tipos de valor y `typeof`

Todo valor tiene un **tipo**, que decide qué se puede hacer con él. Los que se usan en la unidad:

| Tipo | Qué es | Ejemplo |
|---|---|---|
| `string` | Texto; va entre comillas simples, dobles o invertidas | `'Hola'` |
| `number` | Número; los decimales con punto | `4`, `7.5` |
| `boolean` | Valor lógico; solo `true` o `false` | `true` |
| `undefined` | Valor de una variable a la que no se ha dado valor | `undefined` |
| `null` | Ausencia de valor puesta a propósito | `null` |

El operador `typeof` seguido de un valor dice de qué tipo es.

Los textos entre **comillas invertidas** (`` ` ``) se llaman **plantillas** y permiten meter el valor de una variable en medio del texto escribiendo `${nombre}`.

Dos operadores que conviene tener claros desde el principio:

- **`+`** suma si los dos lados son números y **junta textos** si alguno es texto. Por eso `2 + 3` da `5` y `'2' + 3` da `'23'`: el texto manda.
- Para **comparar** se usa **`===`**, que exige igual valor **e igual tipo**; su contrario es `!==`. Existe también `==`, que convierte los tipos antes de comparar y da resultados sorprendentes (`5 == '5'` es verdadero). **No se usa `==`.**

```javascript
// Variables: const no se puede reasignar; let sí.
const modulo = 'Lenguajes de marcas';
let intentos = 0;
intentos = intentos + 1;
console.log(modulo);
console.log(intentos);

// Cada valor tiene un tipo; typeof lo dice.
console.log(typeof modulo);
console.log(typeof intentos);
console.log(typeof true);
console.log(typeof undefined);

// Plantilla de texto: comillas invertidas y ${...}.
console.log(`Intento número ${intentos} de ${modulo}`);

// El operador + suma números y junta textos.
console.log(2 + 3);
console.log('2' + 3);

// === compara valor y tipo; == convierte tipos antes de comparar.
console.log(5 === '5');
console.log(5 == '5');
console.log(5 !== '5');
```

Resultado en la Consola, línea a línea:

```text
Lenguajes de marcas
1
string
number
boolean
undefined
Intento número 1 de Lenguajes de marcas
5
23
false
true
true
```

> **Error frecuente.** `typeof null` da `'object'`: es una rareza histórica del lenguaje que se conserva por compatibilidad, no un fallo de tu código. Lo mismo ocurre con las listas y los objetos, que también dan `'object'`.

### 2.3 Listas (arrays) y objetos

Una **lista** (en inglés, *array*) guarda varios valores ordenados. Se escribe entre corchetes y con los valores separados por comas. Cada valor tiene una **posición** (índice), y **la primera es la 0**, no la 1: el primer elemento es `lista[0]` y el último es `lista[lista.length - 1]`. La propiedad `length` dice cuántos valores hay; el método `push(valor)` añade uno al final. (Un **método** es una función que pertenece a un valor; se escribe con punto y paréntesis: `lista.push('XML')`.)

Un **objeto** agrupa datos con nombre. Se escribe entre llaves, y cada dato lleva un nombre, dos puntos y su valor; cada uno de esos datos con nombre es una **propiedad**. Se lee con un punto (`alumna.nombre`) o con corchetes y el nombre entre comillas (`alumna['modulos']`). Lo más habitual en una web es una **lista de objetos**.

Observa una cosa en el ejemplo: la lista está declarada con `const` y aun así se le añade un valor con `push`. Es correcto: `const` impide **reasignar la variable** (`lenguajes = otra cosa`), pero no impide **modificar el contenido** de la lista o del objeto al que apunta.

```javascript
// Una lista (array): corchetes, valores separados por comas, posiciones desde 0.
const lenguajes = ['HTML', 'CSS', 'JavaScript'];
console.log(lenguajes[0]);
console.log(lenguajes.length);
lenguajes.push('XML');
console.log(lenguajes.length);
console.log(lenguajes[lenguajes.length - 1]);

// Un objeto: llaves, nombre: valor. Cada nombre es una propiedad.
const alumna = { nombre: 'Ana', curso: '1º DAW', modulos: 8 };
console.log(alumna.nombre);
alumna.curso = '2º DAW';
console.log(alumna.curso);
console.log(alumna['modulos']);

// Una lista de objetos: lo más habitual en una web.
const proyectos = [
  { titulo: 'Portfolio', nota: 8 },
  { titulo: 'Blog', nota: 6 }
];
console.log(proyectos.length);
console.log(proyectos[1].titulo);
```

```text
HTML
3
4
XML
Ana
2º DAW
8
2
Blog
```

### 2.4 Funciones

Una **función** es un bloque de instrucciones con nombre que se puede ejecutar cuando se necesite. Se declara con la palabra `function`, un nombre, los **parámetros** entre paréntesis (los datos que recibe) y el cuerpo entre llaves. Con **`return`** devuelve un resultado; si no hay `return`, devuelve `undefined`. Se **ejecuta** («se llama») escribiendo su nombre y paréntesis con los valores, que se llaman **argumentos**.

Hay una forma corta de escribir funciones, la **función flecha** (`(n) => n * 2`), que verás en muchos ejemplos. Hace lo mismo para casos simples; en esta unidad usamos `function` para las que tienen nombre porque se lee mejor.

Y una idea clave para los eventos del apartado 6: **una función es un valor**, y por tanto se puede **pasar a otra función** como argumento. La función que se pasa para que otra la ejecute más tarde se llama **función de retorno de llamada** (*callback*).

```javascript
// Una función: nombre, parámetros entre paréntesis y return con el resultado.
function saludar(nombre) {
  return 'Hola, ' + nombre;
}
console.log(saludar('Ana'));

function area(base, altura) {
  return base * altura;
}
console.log(area(3, 4));

// Sin return, la función devuelve undefined.
function sinReturn(x) {
  x * 2;
}
console.log(sinReturn(5));

// Función flecha: otra forma de escribir una función corta.
const doble = (n) => n * 2;
console.log(doble(21));

// Una función se puede pasar a otra como un valor.
function repetir(veces, accion) {
  for (let i = 0; i < veces; i++) {
    accion(i);
  }
}
repetir(3, function (vuelta) {
  console.log('vuelta ' + vuelta);
});
```

```text
Hola, Ana
12
undefined
42
vuelta 0
vuelta 1
vuelta 2
```

### Comprueba lo que has entendido

1. ¿Qué da `'2' + 3`? ¿Y `2 + 3`?
   *`'23'` y `5`: si uno de los lados es texto, `+` junta textos.*
2. ¿En qué posición está el último elemento de una lista de 4?
   *En la 3, porque se empieza a contar en 0: `lista[lista.length - 1]`.*
3. ¿Por qué se puede hacer `push` sobre una lista declarada con `const`?
   *Porque `const` impide reasignar la variable, no cambiar el contenido de la lista.*
4. ¿Qué devuelve una función sin `return`?
   *`undefined`.*

---

## 3. Decisiones y bucles

Un programa útil necesita **decidir** (hacer una cosa u otra según una condición) y **repetir** (hacer lo mismo con cada elemento). Los dos se usan en cuanto trabajas con listas de elementos de la página.

### 3.1 Decisiones: `if`, `else if` y `else`

La instrucción **`if`** ejecuta un bloque de código solo si su **condición** es verdadera. Puede completarse con **`else if`** (otra condición, que solo se mira si las anteriores fallaron) y **`else`** (lo que se ejecuta si ninguna se cumplió). Se ejecuta **como mucho una rama**: la primera cuya condición sea verdadera. Los bloques van siempre entre llaves.

Para escribir condiciones se usan los operadores de comparación `===`, `!==`, `<`, `>`, `<=` y `>=`, que devuelven `true` o `false`, y los **operadores lógicos**:

| Operador | Significa | Es verdadero cuando |
|---|---|---|
| `&&` | y | las dos condiciones son verdaderas |
| `\|\|` | o | al menos una es verdadera |
| `!` | no | la condición es falsa |

Un `if` acepta cualquier valor como condición, no solo `true` y `false`. Cuentan como **falsos** el `0`, el texto vacío `''`, `null`, `undefined` (y `false`); el resto cuenta como **verdadero**, incluida una lista vacía `[]`. Es útil porque `querySelector` devuelve `null` cuando no encuentra nada (apartado 4), y así puedes escribir `if (elemento)` para comprobar que existe.

```javascript
// if / else if / else: se ejecuta solo la primera rama cuya condición es verdadera.
function calificar(nota) {
  if (nota >= 9) {
    return 'Sobresaliente';
  } else if (nota >= 7) {
    return 'Notable';
  } else if (nota >= 5) {
    return 'Aprobado';
  } else {
    return 'Suspenso';
  }
}
console.log(calificar(9.5));
console.log(calificar(7));
console.log(calificar(5));
console.log(calificar(3));

// Operadores lógicos: && (y), || (o), ! (no).
const edad = 20;
const tieneCarnet = false;
console.log(edad >= 18 && tieneCarnet);
console.log(edad >= 18 || tieneCarnet);
console.log(!tieneCarnet);

// Un if acepta cualquier valor: unos cuentan como falsos y el resto como verdaderos.
function comoCondicion(valor) {
  if (valor) {
    return 'verdadero';
  } else {
    return 'falso';
  }
}
console.log(comoCondicion(0));
console.log(comoCondicion(''));
console.log(comoCondicion(null));
console.log(comoCondicion(undefined));
console.log(comoCondicion(1));
console.log(comoCondicion('texto'));
console.log(comoCondicion([]));
```

```text
Sobresaliente
Notable
Aprobado
Suspenso
false
true
true
falso
falso
falso
falso
verdadero
verdadero
verdadero
```

### 3.2 Bucles: `for`, `for...of` y `while`

Un **bucle** repite un bloque de código. Los tres que se usan:

- **`for` clásico**: `for (inicio; condición; paso)`. Útil cuando necesitas el **índice**. `i++` suma 1 a `i`.
- **`for...of`**: recorre **los valores** de una lista, uno a uno, sin índice. Es el que más vas a usar con elementos de la página.
- **`while`**: repite mientras una condición sea verdadera. Cuidado: si la condición nunca se vuelve falsa, el bucle no termina y el navegador se bloquea.

Dos añadidos: **`+=`** suma a una variable (`suma += n` es lo mismo que `suma = suma + n`) y **`break`** sale del bucle antes de tiempo.

```javascript
// for clásico: inicio; condición; paso.
for (let i = 1; i <= 3; i++) {
  console.log('Vuelta ' + i);
}

// Recorrer una lista con índice.
const modulos = ['LMSGI', 'Programación', 'Bases de datos'];
for (let i = 0; i < modulos.length; i++) {
  console.log(i + ': ' + modulos[i]);
}

// for...of: recorre los valores, sin índice.
for (const modulo of modulos) {
  console.log(modulo);
}

// Acumular un total con +=.
let suma = 0;
for (const n of [4, 8, 15]) {
  suma += n;
}
console.log(suma);

// while: repite mientras la condición sea verdadera.
let n = 3;
while (n > 0) {
  console.log(n);
  n = n - 1;
}
console.log('¡Ya!');

// break: sale del bucle.
for (const modulo of modulos) {
  if (modulo === 'Programación') {
    console.log('encontrado');
    break;
  }
  console.log('no es ' + modulo);
}
```

```text
Vuelta 1
Vuelta 2
Vuelta 3
0: LMSGI
1: Programación
2: Bases de datos
LMSGI
Programación
Bases de datos
27
3
2
1
¡Ya!
no es LMSGI
encontrado
```

> **Alternativa y criterio.** Las listas tienen también un método `forEach(función)` que ejecuta una función con cada valor. Hace lo mismo que `for...of`. Se prefiere `for...of` en esta unidad porque permite usar `break` y porque se lee igual que una frase («para cada módulo de la lista»); `forEach` no admite `break`.

### Comprueba lo que has entendido

1. Si `nota` vale 7, ¿qué rama se ejecuta en la función `calificar` del ejemplo?
   *La de `nota >= 7`, que devuelve `'Notable'`; las ramas siguientes ya no se miran.*
2. ¿`[]` cuenta como verdadero o como falso en un `if`?
   *Como verdadero: solo `0`, `''`, `null`, `undefined` y `false` cuentan como falsos.*
3. ¿Cuándo usarías un `for` clásico en lugar de `for...of`?
   *Cuando necesitas el índice de cada elemento, además del valor.*
4. ¿Qué hace `break`?
   *Termina el bucle de inmediato, sin completar las vueltas que queden.*

---

## 4. El DOM y cómo seleccionar elementos

### 4.1 Qué es el DOM

Cuando el navegador lee un documento HTML, no lo guarda como texto: construye en memoria un **árbol** con un nodo por cada elemento, cada atributo y cada fragmento de texto. A ese árbol se le llama **DOM** (*Document Object Model*, «modelo de objetos del documento»). El DOM es lo que ves en la pestaña de elementos de las herramientas de desarrollo, y es lo que JavaScript puede **leer y modificar**: cuando un script cambia el DOM, el navegador actualiza lo que se ve en pantalla. Fíjate en lo que eso implica: **un script no cambia el archivo HTML, cambia el árbol que el navegador tiene en memoria**. Al recargar la página, los cambios desaparecen.

Para la página de trabajo, la parte del árbol que importa es esta (solo elementos; cada sangría es un nivel de «hijo»):

```plaintext
document
└── html
    ├── head
    │   ├── title
    │   ├── link
    │   └── script
    └── body
        ├── header
        │   ├── p
        │   └── nav
        │       └── ul
        │           └── li × 3  (cada uno con un a)
        ├── main#contenido
        │   ├── h1
        │   ├── p.presentacion
        │   ├── p#mas-info
        │   ├── section
        │   │   ├── h2
        │   │   └── ul#habilidades → li × 3
        │   ├── button#saludar
        │   ├── button#tema
        │   └── p#mensaje
        └── footer
```

El punto de entrada al árbol es el objeto **`document`**: un objeto que el navegador pone a disposición de tu script y que representa la página entera. Todo empieza ahí.

Dos términos que se usan constantemente: un elemento **hijo** es el que está dentro de otro (`li` es hijo de `ul`), y el **padre** es el que lo contiene.

### 4.2 `querySelector` y `querySelectorAll`

Para elegir elementos se usan dos métodos de `document`. Los dos reciben **un selector de CSS escrito entre comillas**, exactamente igual que el que escribirías en una hoja de estilo (el de la unidad 3: `h1`, `.presentacion`, `#habilidades`, `nav a`, `[aria-current="page"]`). Esa es su gran ventaja: **no hay nada nuevo que aprender sobre selectores**.

- **`document.querySelector(selector)`** devuelve **el primer elemento** que cumple el selector, o **`null`** si no hay ninguno.
- **`document.querySelectorAll(selector)`** devuelve **todos** los elementos que lo cumplen, en una **lista** (más exactamente, una `NodeList`). Si no hay ninguno, devuelve una lista vacía (longitud 0), no `null`. Esa lista **no se actualiza sola**: es una fotografía del momento en que se hizo la selección (lo verás en el apartado 7).

La lista de `querySelectorAll` se recorre con `for...of` y tiene `length`, igual que una lista normal.

Cada elemento elegido es un **objeto** con propiedades y métodos. Las dos que usamos aquí: `textContent` (el texto que contiene) y `getAttribute('nombre')` (el valor de un atributo). En el apartado 5 se estudian a fondo.

```javascript
// querySelector devuelve el primer elemento que cumple el selector CSS.
const titulo = document.querySelector('h1');
console.log(titulo.textContent);

// Una clase se elige con punto, igual que en CSS.
const presentacion = document.querySelector('.presentacion');
console.log(presentacion.textContent);

// Un selector descendiente: un enlace dentro de nav.
const primerEnlace = document.querySelector('nav a');
console.log(primerEnlace.textContent);

// Un atributo se elige entre corchetes.
const actual = document.querySelector('[aria-current="page"]');
console.log(actual.textContent);

// Un identificador se elige con almohadilla.
const lista = document.querySelector('#habilidades');
console.log(lista.children.length);

// querySelectorAll devuelve TODOS los elementos que cumplen el selector.
const enlacesMenu = document.querySelectorAll('nav a');
console.log(enlacesMenu.length);

// Se recorre con for...of.
for (const enlace of enlacesMenu) {
  console.log(enlace.textContent + ' -> ' + enlace.getAttribute('href'));
}

// Si no hay ninguno, querySelector devuelve null y querySelectorAll una lista vacía.
console.log(document.querySelector('.no-existe'));
console.log(document.querySelectorAll('.no-existe').length);

// Alternativa antigua para un identificador: getElementById (sin almohadilla).
console.log(document.getElementById('contenido').tagName);
```

Resultado en la Consola, línea a línea (para el código de arriba, con la página de trabajo):

```text
Ana Martín
Estudiante de Desarrollo de Aplicaciones Web. Aquí reúno lo que voy aprendiendo.
Inicio
Inicio
3
3
Inicio -> index.html
Sobre mí -> sobre-mi.html
Contacto -> contacto.html
null
0
MAIN
```

Qué ha pasado en cada línea de la salida: el título `h1`; el texto del párrafo de clase `presentacion`; el texto del primer enlace dentro de `nav`; el enlace marcado con `aria-current="page"` (que es también «Inicio»); los tres hijos de la lista de habilidades; los tres enlaces del menú (`querySelectorAll`); sus textos y destinos recorridos con `for...of`; `null` porque el selector `.no-existe` no encuentra nada; `0` porque `querySelectorAll` devuelve una lista vacía; y `MAIN`, que es el nombre de la etiqueta que da el DOM (en mayúsculas).

> **Alternativa y criterio.** Antes de que existieran estos dos métodos se usaban `getElementById('id')`, `getElementsByClassName('clase')` y `getElementsByTagName('etiqueta')`, y los verás en muchos materiales. Siguen funcionando, pero cada uno solo sabe buscar de una manera. `querySelector` y `querySelectorAll` se prefieren porque **con una sola herramienta puedes buscar de cualquier forma, usando una sintaxis (la de CSS) que ya conoces**. El único matiz es que `getElementById` no lleva almohadilla (`getElementById('contenido')`, pero `querySelector('#contenido')`).

> **Error frecuente.** Escribir mal el selector (por ejemplo, olvidar el punto de una clase) y no comprobar el resultado: `querySelector` devuelve `null` y la siguiente línea falla con un error de tipo (apartado 9). Antes de usar el resultado, o bien compruebas con `console.log` que no es `null`, o bien usas `if (elemento) { ... }` (apartado 3.1). Y otro: confundir `querySelector` con `querySelectorAll`: el primero devuelve **un** elemento y el segundo **una lista**, y una lista no tiene `textContent` propio.

> **Nota técnica.** Una vez que has elegido un elemento, puedes guardarlo en una variable con `const` y reutilizarlo; buscarlo una sola vez es más claro y más eficiente que repetir `document.querySelector(...)` en cada línea.

### Comprueba lo que has entendido

1. ¿Qué devuelve `document.querySelector('.titulo')` si no hay ningún elemento con esa clase?
   *`null`.*
2. ¿Y `document.querySelectorAll('.titulo')`?
   *Una lista vacía, con `length` igual a 0.*
3. ¿Por qué `querySelector` y `querySelectorAll` son más cómodos que `getElementById`?
   *Porque usan los selectores de CSS, que ya conoces, para buscar por cualquier criterio con la misma herramienta.*
4. Tu script modifica un elemento de la página. ¿Cambia el archivo `index.html`?
   *No: cambia el DOM, el árbol que el navegador tiene en memoria. Al recargar, el cambio desaparece.*

---

## 5. Leer y modificar contenido y atributos

### 5.1 El texto de un elemento: `textContent`

Cada elemento del DOM tiene una propiedad **`textContent`** con todo el texto que contiene. Se puede **leer** (`const t = titulo.textContent;`) y **escribir** (`titulo.textContent = 'Nuevo texto';`): al asignarle un valor, el contenido del elemento se sustituye por ese texto y el navegador lo repinta.

### 5.2 Los atributos: `getAttribute`, `setAttribute`, `hasAttribute` y `removeAttribute`

Un **atributo** es el dato extra que se escribe dentro de la etiqueta (`href`, `src`, `alt`, `class`, `aria-current`…). Cuatro métodos del elemento permiten manejarlos:

| Método | Qué hace |
|---|---|
| `getAttribute('nombre')` | Devuelve el valor del atributo (o `null` si no existe) |
| `setAttribute('nombre', 'valor')` | Crea el atributo o cambia su valor |
| `hasAttribute('nombre')` | Dice si el atributo existe (`true` o `false`) |
| `removeAttribute('nombre')` | Elimina el atributo |

### 5.3 El título de la pestaña: `document.title`

El objeto `document` tiene una propiedad `title` con el texto del elemento `title` del `head`, el que aparece en la pestaña del navegador. Se lee y se escribe igual que `textContent`.

### 5.4 `textContent` frente a `innerHTML`

Además de `textContent`, un elemento tiene **`innerHTML`**, que lee o escribe el contenido **interpretándolo como HTML**. La diferencia se ve en el ejemplo siguiente: con `textContent`, el texto `<strong>Hola</strong>` se muestra tal cual, con sus símbolos `<` y `>`; con `innerHTML`, el navegador entiende `<strong>` como una etiqueta y crea un elemento.

```javascript
// Leer y cambiar el texto de un elemento: textContent.
const titulo = document.querySelector('h1');
console.log(titulo.textContent);
titulo.textContent = 'Ana Martín Gil';
console.log(titulo.textContent);

// Leer, comprobar y cambiar atributos.
const correo = document.querySelector('footer a');
console.log(correo.getAttribute('href'));
console.log(correo.hasAttribute('target'));
correo.setAttribute('href', 'mailto:ana@example.com');
correo.setAttribute('target', '_blank');
console.log(correo.getAttribute('href'));
console.log(correo.hasAttribute('target'));
correo.removeAttribute('target');
console.log(correo.hasAttribute('target'));

// El título de la pestaña es una propiedad de document.
console.log(document.title);
document.title = 'Ana Martín · Inicio';
console.log(document.title);

// textContent trata el texto como texto; innerHTML lo interpreta como HTML.
const mensaje = document.querySelector('#mensaje');
mensaje.textContent = '<strong>Hola</strong>';
console.log(mensaje.innerHTML);
mensaje.innerHTML = '<strong>Hola</strong>';
console.log(mensaje.innerHTML);
console.log(mensaje.textContent);
```

```text
Ana Martín
Ana Martín Gil
mailto:ana.martin@example.com
false
mailto:ana@example.com
true
false
Inicio · Portfolio de Ana Martín
Ana Martín · Inicio
&lt;strong&gt;Hola&lt;/strong&gt;
<strong>Hola</strong>
Hola
```

Línea a línea de la salida: el título original; el título tras cambiarlo; el `href` del enlace del pie; `false` porque todavía no tiene `target`; el nuevo `href`; `true` tras ponerle `target`; `false` tras quitárselo; el título original de la pestaña y el nuevo; y por último las tres lecturas del párrafo de mensaje. La primera es `&lt;strong&gt;Hola&lt;/strong&gt;`: el navegador ha **escapado** los símbolos (`<` se guarda como `&lt;`) para que se vean como texto. La segunda es `<strong>Hola</strong>`: ahora sí es un elemento. Y `textContent` de ese elemento da solo `Hola`, porque el texto es lo que hay dentro de la etiqueta.

> **Alternativa y criterio.** Para cambiar texto, **usa `textContent`**. `innerHTML` interpreta como HTML lo que le des; si ese texto viene de una persona (un formulario, un comentario) y contiene etiquetas o un script, se **ejecutaría en la página de otra persona**: es el ataque conocido como XSS (*cross-site scripting*). MDN lo desaconseja para meter texto. `innerHTML` solo es aceptable con HTML escrito por ti, nunca con datos de usuarios; y para crear elementos hay una forma más segura (apartado 6.3).

> **Error frecuente.** Escribir `titulo.textContent()` con paréntesis (una propiedad no es una función; da un error de tipo) o `getAttribute` con el nombre sin comillas (`getAttribute(href)`: JavaScript lo toma por una variable que no existe).

> **Nota técnica.** Los elementos tienen también propiedades directas para muchos atributos (`enlace.href`, `imagen.alt`). `getAttribute` devuelve exactamente lo que está escrito en el HTML, mientras que `enlace.href` devuelve la dirección completa ya resuelta. Para aprender y para ser predecible, esta unidad usa los cuatro métodos de atributos.

### Comprueba lo que has entendido

1. ¿Qué instrucción cambia el texto del elemento guardado en `titulo` a «Hola»?
   *`titulo.textContent = 'Hola';`*
2. ¿Qué hace `enlace.setAttribute('target', '_blank')` si el enlace ya tenía `target`?
   *Cambia su valor, no crea otro atributo.*
3. ¿Por qué se desaconseja `innerHTML` para mostrar texto escrito por una persona?
   *Porque interpreta el texto como HTML y podría ejecutar código malicioso (XSS).*
4. ¿Qué devuelve `getAttribute('target')` si el elemento no tiene ese atributo?
   *`null`.*

---

## 6. Eventos y creación de elementos

### 6.1 Qué es un evento

Hasta ahora los scripts se ejecutan una vez, al cargar la página. Pero lo habitual es que algo ocurra **cuando la persona hace algo**. Un **evento** es algo que sucede en la página y que el navegador detecta: una pulsación (`click`), una tecla, el envío de un formulario… Programar la reacción tiene tres piezas:

1. **Un elemento** donde ocurre el evento (por ejemplo, un botón).
2. **Un tipo de evento** (el nombre, entre comillas: `'click'`).
3. **Una función** que se ejecutará cuando ocurra, llamada **manejador del evento** (*event handler*).

Se unen con **`addEventListener`**: `elemento.addEventListener('click', funcion);` significa «cuando ocurra un `click` en este elemento, ejecuta esta función». Fíjate en que la función se pasa **sin paréntesis** (`saludar`, no `saludar()`): lo que se entrega es la función como valor, para que el navegador la ejecute más tarde; con paréntesis, se ejecutaría en ese mismo instante.

Algunos tipos de evento frecuentes:

| Evento | Se produce cuando… |
|---|---|
| `click` | se pulsa un elemento con el ratón (o con el teclado, en un botón) |
| `dblclick` | doble pulsación |
| `input` | el usuario escribe en un campo de texto |
| `change` | el usuario termina de cambiar un campo (por ejemplo, una lista desplegable) |
| `submit` | se envía un formulario |
| `keydown` | se pulsa una tecla |
| `mouseover` | el ratón entra en un elemento |

### 6.2 El objeto del evento y `preventDefault`

Cuando el navegador ejecuta tu función, le entrega un **objeto con los datos del evento**. Si declaras un parámetro (por convención se llama `evento`), lo recibes. Dos cosas útiles de ese objeto: **`evento.target`**, el elemento donde ocurrió el evento, y **`evento.preventDefault()`**, que cancela la acción por defecto del navegador (por ejemplo, que un enlace te lleve a otra página, o que un formulario se envíe).

En el ejemplo, un botón cuenta las pulsaciones y los tres enlaces del menú avisan en la Consola de cuál se ha pulsado, sin llevar a otra página:

```javascript
const boton = document.querySelector('#saludar');
const mensaje = document.querySelector('#mensaje');
let veces = 0;

// La función que se ejecuta cuando ocurre el evento.
function saludar() {
  veces = veces + 1;
  mensaje.textContent = 'Has pulsado ' + veces + ' vez/veces';
}

// addEventListener: «cuando ocurra este evento en este elemento, ejecuta esta función».
boton.addEventListener('click', saludar);

// La función recibe un objeto con los datos del evento (aquí, evento).
function avisar(evento) {
  evento.preventDefault();
  console.log('Has pulsado: ' + evento.target.textContent);
}

// Un mismo evento en varios elementos.
for (const enlace of document.querySelectorAll('nav a')) {
  enlace.addEventListener('click', avisar);
}
```

Para ver el resultado hay que **hacer algo en la página**: pulsa dos veces «Saludar» y una vez «Sobre mí». Después de eso, la Consola muestra:

```text
Has pulsado: Sobre mí
```

Y el párrafo `#mensaje` de la página muestra: «Has pulsado 2 vez/veces». (En el ejemplo, la cuenta tiene el texto «vez/veces» porque el código no distingue singular y plural; mejorarlo con un `if` es un buen ejercicio.)

> **Alternativa y criterio.** También existen atributos como `onclick="saludar()"` escritos directamente en el HTML. Se desaconsejan: mezclan comportamiento con contenido, solo permiten un manejador por evento y no se pueden reutilizar. `addEventListener` mantiene el JavaScript en su archivo, permite varios manejadores para el mismo evento y deja el HTML limpio.

> **Error frecuente.** Escribir `boton.addEventListener('click', saludar())` con paréntesis: la función se ejecuta en el momento de escribirlo (no al pulsar) y lo que se registra como manejador es lo que devuelve, es decir `undefined`.

### 6.3 Crear elementos: `createElement`, `append`, `prepend` y `before`

Para añadir algo nuevo a la página se hacen **dos pasos separados**:

1. **Crear** el elemento con `document.createElement('etiqueta')`. Existe en memoria, pero **todavía no está en la página**. Se le pone contenido con `textContent` y atributos con `setAttribute`.
2. **Colocarlo** en el árbol, respecto a otro elemento que ya está:
   - `padre.append(nuevo)`: lo añade **al final** del padre (puede recibir varios elementos a la vez).
   - `padre.prepend(nuevo)`: lo añade **al principio**.
   - `referencia.before(nuevo)`: lo coloca **justo antes** de la referencia (y `after`, justo después).

Para crear una estructura (un `li` con un enlace dentro, o una sección con una lista) se crean todos los elementos, se montan entre sí con `append` y **al final se coloca el conjunto una sola vez**. Y cuando los datos están en una lista, se crean los elementos dentro de un bucle `for...of`.

```javascript
// 1. Crear un elemento (todavía no está en la página).
const nueva = document.createElement('li');
nueva.textContent = 'JavaScript';

// 2. Colocarlo en la página: append lo añade al final del elemento.
const lista = document.querySelector('#habilidades');
lista.append(nueva);
console.log(lista.children.length);

// prepend lo añade al principio.
const primera = document.createElement('li');
primera.textContent = 'Lenguajes de marcas';
lista.prepend(primera);
console.log(lista.firstElementChild.textContent);
console.log(lista.lastElementChild.textContent);

// Un enlace nuevo en el menú: crear li, crear a, ponerle atributos y montarlos.
const menu = document.querySelector('nav ul');
const item = document.createElement('li');
const enlace = document.createElement('a');
enlace.textContent = 'Proyectos';
enlace.setAttribute('href', 'proyectos.html');
item.append(enlace);
menu.append(item);
console.log(document.querySelectorAll('nav a').length);

// Crear varios elementos desde una lista de datos.
const idiomas = ['Español', 'Inglés'];
const seccion = document.createElement('section');
const subtitulo = document.createElement('h2');
subtitulo.textContent = 'Idiomas';
const listaIdiomas = document.createElement('ul');
for (const idioma of idiomas) {
  const li = document.createElement('li');
  li.textContent = idioma;
  listaIdiomas.append(li);
}
seccion.append(subtitulo, listaIdiomas);

// before coloca el elemento justo antes de otro.
document.querySelector('#saludar').before(seccion);
console.log(seccion.outerHTML);
```

```text
4
Lenguajes de marcas
JavaScript
4
<section><h2>Idiomas</h2><ul><li>Español</li><li>Inglés</li></ul></section>
```

Qué significa cada línea: la lista de habilidades pasa de 3 a 4 elementos al añadir uno; el primero de la lista es ahora «Lenguajes de marcas» y el último «JavaScript»; el menú pasa de 3 a 4 enlaces; y la última línea es el HTML de la sección que se ha creado entera con un bucle (`outerHTML` es el HTML del propio elemento, etiqueta incluida).

> **Alternativa y criterio.** Una forma «rápida» de crear contenido es escribir una cadena de HTML en `innerHTML`: `lista.innerHTML += '<li>JavaScript</li>'`. **No se usa aquí** por dos razones: es la vía del ataque XSS del apartado 5.4 si el texto procede de una persona, y reconstruye todo el contenido de la lista (los elementos ya existentes se recrean, y pierden cualquier manejador de evento que tuvieran). `createElement` más `textContent` es seguro y exacto. Y entre `append` y la forma antigua `appendChild`, se prefiere `append`: acepta varios elementos de una vez y es más corta; `appendChild` solo admite uno.

> **Error frecuente.** Crear el elemento y olvidarse de colocarlo (`createElement` no lo añade a la página, y no verás nada), o colocar el mismo elemento dos veces creyendo que se copia: un elemento solo puede estar en un sitio, así que la segunda colocación lo **mueve**. Si necesitas dos, crea dos.

### Comprueba lo que has entendido

1. ¿Qué diferencia hay entre `boton.addEventListener('click', saludar)` y `boton.addEventListener('click', saludar())`?
   *La primera pasa la función para que se ejecute al pulsar; la segunda la ejecuta en ese momento y registra su resultado.*
2. ¿Para qué sirve `evento.preventDefault()` en un enlace?
   *Para evitar que el navegador siga el enlace y cambie de página.*
3. Acabas de escribir `const p = document.createElement('p');` y no ves nada en la página. ¿Por qué?
   *Porque el elemento existe en memoria pero no se ha colocado en el árbol: falta un `append`, `prepend` o `before`.*
4. ¿Qué diferencia hay entre `append` y `prepend`?
   *`append` añade al final del elemento; `prepend`, al principio.*

---

## 7. Eliminar elementos

### 7.1 `remove()`

Para quitar un elemento de la página se llama a su método **`remove()`**: `elemento.remove();`. El elemento desaparece del DOM (y de la pantalla). Si lo vuelves a buscar con `querySelector`, ya no está: devuelve `null`.

### 7.2 Quitar varios elementos

Para quitar un grupo de elementos se **selecciona con `querySelectorAll`**, se recorre con `for...of` y se llama a `remove()` en cada uno, normalmente dentro de un `if` que decide a cuáles. Recuerda que la lista que devolvió `querySelectorAll` es una fotografía: aunque quites elementos de la página, **la variable sigue teniendo la longitud que tenía** (hay que volver a buscar para ver el número real).

### 7.3 Vaciar un elemento: `replaceChildren()`

Para quitar **todo lo que hay dentro** de un elemento, pero dejar el elemento, se usa **`replaceChildren()`** sin argumentos: `lista.replaceChildren();`.

```javascript
// remove() quita el elemento de la página.
const masInfo = document.querySelector('#mas-info');
masInfo.remove();
console.log(document.querySelector('#mas-info'));

// Quitar varios: recorrer la selección y quitar cada uno.
const habilidades = document.querySelectorAll('#habilidades li');
for (const habilidad of habilidades) {
  if (habilidad.textContent !== 'Python') {
    habilidad.remove();
  }
}
console.log(document.querySelectorAll('#habilidades li').length);

// La lista que devolvió querySelectorAll no se actualiza sola: sigue teniendo 3.
console.log(habilidades.length);

// Vaciar un elemento entero.
document.querySelector('#habilidades').replaceChildren();
console.log(document.querySelector('#habilidades').children.length);

// Alternativa antigua: pedírselo al padre con removeChild.
const mensaje = document.querySelector('#mensaje');
mensaje.parentElement.removeChild(mensaje);
console.log(document.querySelector('#mensaje'));
```

```text
null
1
3
0
null
```

Línea a línea: `null` (el párrafo «Más sobre mí» ya no existe); `1` (de las 3 habilidades solo queda `Python`); `3` (la variable `habilidades` conserva la lista original); `0` (la lista quedó vacía tras `replaceChildren`); y `null` (el párrafo `#mensaje` ya se ha eliminado).

> **Alternativa y criterio.** La forma antigua de eliminar es pedírselo al padre: `padre.removeChild(hijo)`. Funciona (el ejemplo la muestra con `mensaje.parentElement`), pero obliga a localizar al padre. `elemento.remove()` hace lo mismo con menos pasos y se lee mejor, así que es la que se usa. `removeChild` te interesa conocerla porque aparece en código ya escrito.

> **Error frecuente.** Vaciar con `elemento.textContent = ''` o `innerHTML = ''` es válido y verás ejemplos así, pero `replaceChildren()` expresa mejor la intención. Y quitar un elemento que no existe: `document.querySelector('.nada').remove()` falla porque `querySelector` devolvió `null` y `null` no tiene métodos (apartado 9).

> **Nota técnica.** Eliminar un elemento del DOM no lo elimina del archivo HTML: es un cambio en memoria, igual que al crear. Recarga la página y vuelve a aparecer.

### Comprueba lo que has entendido

1. ¿Qué hace `document.querySelector('#aviso').remove();` si no existe `#aviso`?
   *Falla con un error, porque `querySelector` devuelve `null` y `null` no tiene el método `remove`.*
2. ¿Qué diferencia hay entre `elemento.remove()` y `elemento.replaceChildren()`?
   *`remove()` quita el propio elemento; `replaceChildren()` deja el elemento pero vacío.*
3. Tras quitar elementos de una selección de `querySelectorAll`, ¿cambia su `length`?
   *No: la lista es una fotografía del momento de la selección; hay que volver a seleccionar.*

---

## 8. Modificar los estilos

Hay dos formas de cambiar el aspecto de un elemento desde JavaScript.

### 8.1 Estilo directo: la propiedad `style`

Cada elemento tiene una propiedad **`style`** que permite fijar propiedades de CSS **directamente en el elemento** (es el equivalente al atributo `style=""` de HTML). Los nombres de propiedades compuestas de varias palabras se escriben en **camelCase** (sin guion, con mayúscula en la segunda palabra): `background-color` pasa a `backgroundColor`. Los valores van entre comillas, como texto.

### 8.2 Cambiar clases: `classList`

La alternativa es **no escribir estilos en JavaScript**, sino **cambiar la clase** del elemento y dejar que sea la hoja de estilo la que decida cómo se ve. Cada elemento tiene una propiedad **`classList`** con cuatro métodos:

| Método | Qué hace |
|---|---|
| `classList.add('clase')` | Añade la clase (si ya la tenía, no hace nada) |
| `classList.remove('clase')` | Quita la clase; las demás no se tocan |
| `classList.contains('clase')` | Dice si la tiene (`true` o `false`) |
| `classList.toggle('clase')` | La añade si no está y la quita si está; **devuelve `true` si ha quedado puesta y `false` si ha quedado quitada** |

```javascript
const presentacion = document.querySelector('.presentacion');

// 1. Estilo directo: la propiedad style (propiedades CSS en camelCase).
presentacion.style.color = 'crimson';
presentacion.style.backgroundColor = 'lightyellow';
console.log(presentacion.getAttribute('style'));

// 2. Mejor: cambiar clases y dejar el estilo en la hoja CSS.
presentacion.removeAttribute('style');
presentacion.classList.add('destacado');
console.log(presentacion.className);
console.log(presentacion.classList.contains('destacado'));

// toggle: la pone si no está y la quita si está.
console.log(presentacion.classList.toggle('destacado'));
console.log(presentacion.classList.contains('destacado'));
console.log(presentacion.classList.toggle('destacado'));

// remove quita una clase; las demás no se tocan.
presentacion.classList.remove('destacado');
console.log(presentacion.className);

// Ocultar y mostrar un elemento con una clase de la hoja de estilo.
const lista = document.querySelector('#habilidades');
lista.classList.add('oculto');
console.log(lista.className);
```

```text
color: crimson; background-color: lightyellow;
presentacion destacado
true
false
false
true
presentacion
oculto
```

Línea a línea: el atributo `style` con los dos estilos directos (`color: crimson; background-color: lightyellow;`); `presentacion destacado` (el `class` tras quitarle el `style` y añadir `destacado`; la clase original sigue); `true`; `false` (el primer `toggle` quitó `destacado`); `false` (ya no la tiene); `true` (el segundo `toggle` la puso otra vez); `presentacion` (tras `remove`); y `oculto` (la clase de la lista, que en `estilos.css` hace `display: none`).

> **Alternativa y criterio.** **Se prefiere cambiar clases** a escribir estilos en `style`, por las mismas razones que ya aprendiste en CSS: el aspecto se define en un único sitio (la hoja de estilo), el código JavaScript solo decide **cuándo**, no **cómo se ve**, y un cambio de diseño no obliga a tocar el script. El estilo directo solo es razonable para un valor que se calcula en el momento (por ejemplo, un ancho que depende de un número). Además, un estilo puesto en `style` tiene más prioridad que cualquier regla de la hoja de estilo, así que complica la cascada.

> **Error frecuente.** Escribir `elemento.style.background-color` (el guion se interpreta como una resta; debe ser `backgroundColor`) o `classList.add('.destacado')` con el punto: en `classList` se escribe solo el nombre de la clase, sin punto.

### Ejemplo integrador: alternar el tema de la página

Reúne selección, evento, clases y decisión: un botón que alterna una clase del `body` y cambia su propio texto según el estado, y un mensaje construido con una plantilla. La clase `oscuro` ya está definida en `estilos.css`.

```javascript
const boton = document.querySelector('#tema');
const mensaje = document.querySelector('#mensaje');

// Mostrar cuántas habilidades hay, construyendo el texto con una plantilla.
const habilidades = document.querySelectorAll('#habilidades li');
mensaje.textContent = `Sé hacer ${habilidades.length} cosas.`;

// Alternar el tema oscuro y reflejarlo en el texto del botón.
function cambiarTema() {
  document.body.classList.toggle('oscuro');
  if (document.body.classList.contains('oscuro')) {
    boton.textContent = 'Tema claro';
  } else {
    boton.textContent = 'Tema oscuro';
  }
}

boton.textContent = 'Tema oscuro';
boton.addEventListener('click', cambiarTema);
```

Nada más cargar, el botón dice «Tema oscuro» y el mensaje dice «Sé hacer 3 cosas.». Tras pulsar el botón una vez, la clase del `body` es «oscuro», el texto del botón pasa a ser «Tema claro» y el mensaje sigue diciendo «Sé hacer 3 cosas.».

### Comprueba lo que has entendido

1. ¿Cómo se escribe `font-size` en la propiedad `style`?
   *`fontSize`, en camelCase.*
2. ¿Qué devuelve `elemento.classList.toggle('activo')` si el elemento no tenía la clase?
   *`true`: la añade y ha quedado puesta.*
3. ¿Por qué es mejor cambiar la clase que escribir en `style`?
   *Porque el aspecto queda en la hoja de estilo, el script solo decide cuándo, y no se complica la cascada.*

---

## 9. Cuando algo falla: leer los errores

Cuando un script falla, el navegador **no lo avisa en la página**: la página se ve igual, simplemente algo no ocurre. La única pista es un mensaje en la **Consola**, en rojo, con el tipo de error, una descripción y un enlace al archivo y la línea. Aprender a leerlos es tan importante como aprender a escribir código. Cada navegador redacta los mensajes con sus propias palabras (y añade prefijos como «Uncaught»), pero el **tipo** de error y la **línea** son los mismos. Los textos que siguen son los del motor V8 (Chrome y Edge), obtenidos ejecutando los scripts.

Hay cinco errores que cubren casi todo lo que te va a pasar en esta unidad. Cada uno se muestra con el script mínimo que lo provoca:

**1. `TypeError` por `null` — el selector no encuentra nada.**

```javascript
// El selector tiene una errata: la clase real es «presentacion».
const texto = document.querySelector('.presentacio');
console.log(texto.textContent);
```

```text
TypeError: Cannot read properties of null (reading 'textContent')
```

*Causa:* `.presentacio` no existe (falta la «n»), así que `querySelector` devolvió `null` y `null` no tiene `textContent`. *Cómo se arregla:* comprobar el selector, mirando el HTML. El mensaje te dice **qué propiedad** se intentó leer (`textContent`), no el nombre de la variable.

**2. `TypeError` por `null` — el script se ejecuta antes de que exista el elemento.** Es el mismo mensaje con otra causa: el selector es correcto pero la etiqueta `script` no tiene `defer`.

```javascript
// Sin defer, el script se ejecuta antes de que exista el h1.
const titulo = document.querySelector('h1');
console.log(titulo.textContent);
```

```text
TypeError: Cannot read properties of null (reading 'textContent')
```

*Causa:* el `script` está en el `head` **sin `defer`** y se ejecuta antes de que el navegador haya leído el `h1`. *Cómo se arregla:* añadir `defer` a la etiqueta `script`. Cuando un mensaje de «null» no se explica por una errata del selector, **mira primero si falta `defer`**.

**3. `ReferenceError` — un nombre que no existe.**

```javascript
const nombre = 'Ana';
console.log(nombr);
```

```text
ReferenceError: nombr is not defined
```

*Causa:* hay una errata en el nombre de la variable (`nombr` en vez de `nombre`). *Cómo se arregla:* corregir el nombre. Se produce también si usas una variable fuera de donde se declaró.

**4. `TypeError` — reasignar una constante.**

```javascript
const veces = 1;
veces = veces + 1;
console.log(veces);
```

```text
TypeError: Assignment to constant variable.
```

*Causa:* `veces` se declaró con `const`. *Cómo se arregla:* si el valor tiene que cambiar, declararla con `let`.

**5. `SyntaxError` — el código está mal escrito.**

```javascript
console.log('antes');
console.log('Hola';
console.log('después');
```

```text
SyntaxError: missing ) after argument list
```

*Causa:* falta cerrar el paréntesis de la segunda línea. Un `SyntaxError` es distinto de los anteriores: **el script entero no llega a ejecutarse** (no sale ni siquiera el primer mensaje, el `antes`), porque el navegador lo rechaza antes de empezar. La línea que indica el navegador es donde **detectó** el problema, que puede estar una línea más abajo de donde está la errata. *Cómo se arregla:* revisar paréntesis, llaves y comillas desde esa línea hacia arriba.

> **Método de trabajo.** Ante un fallo: (1) abre la Consola y lee el mensaje **completo**, empezando por el tipo de error; (2) mira el archivo y la línea que indica; (3) si es un `null`, comprueba el selector y si falta `defer`; (4) si no ves la causa, añade `console.log` antes de la línea que falla para ver qué valen las variables; (5) corrige **una cosa cada vez** y recarga. No cambies tres cosas a la vez: no sabrás cuál arregló el fallo.

### Comprueba lo que has entendido

1. Tu script falla con «Cannot read properties of null». ¿Qué dos causas revisas primero?
   *Que el selector esté bien escrito y que la etiqueta `script` lleve `defer`.*
2. ¿Qué diferencia hay entre un `SyntaxError` y los demás errores?
   *El `SyntaxError` impide que el script se ejecute por completo; los demás ocurren al ejecutar, y lo que estaba antes de la línea que falla sí se ejecuta.*
3. ¿Por qué la página «se ve bien» aunque el script haya fallado?
   *Porque el HTML y el CSS se muestran con independencia del script; el error solo aparece en la Consola.*

---

## Glosario

- **addEventListener:** método que asocia una función a un tipo de evento de un elemento.
- **Argumento:** valor concreto que se entrega a una función al llamarla.
- **Array (lista):** colección ordenada de valores; se escribe entre corchetes y se accede por posición, empezando en 0.
- **Atributo:** dato extra de una etiqueta HTML (`href`, `class`…).
- **boolean:** tipo con solo dos valores, `true` y `false`.
- **Callback (función de retorno de llamada):** función que se pasa a otra para que esta la ejecute más tarde.
- **classList:** propiedad de un elemento con los métodos `add`, `remove`, `contains` y `toggle` para gestionar sus clases.
- **Cliente:** programa que pide una página; aquí, el navegador.
- **Comentario:** texto del código que el navegador ignora (`//` hasta el final de la línea).
- **Consola:** pestaña de las herramientas de desarrollo donde se ven los mensajes y errores de los scripts.
- **const:** declaración de una variable que no se reasigna.
- **createElement:** método que crea un elemento nuevo en memoria, sin colocarlo en la página.
- **defer:** atributo de `script` que aplaza su ejecución hasta que el HTML se ha leído entero.
- **DOM:** árbol de objetos que el navegador construye a partir del HTML; es lo que JavaScript manipula.
- **document:** objeto que representa la página entera y es el punto de entrada al DOM.
- **ECMAScript:** norma (ECMA-262) que define el lenguaje que conocemos como JavaScript.
- **Elemento:** nodo del DOM que corresponde a una etiqueta HTML.
- **Evento:** suceso en la página que el navegador detecta (una pulsación, una tecla…).
- **Función:** bloque de instrucciones con nombre que se puede ejecutar cuando se necesite.
- **Función flecha:** forma corta de escribir una función: `(n) => n * 2`.
- **Hijo / padre:** un elemento dentro de otro es su hijo; el que lo contiene, su padre.
- **innerHTML:** propiedad que lee o escribe el contenido de un elemento interpretándolo como HTML.
- **let:** declaración de una variable cuyo valor puede cambiar.
- **Manejador de evento:** función que se ejecuta cuando ocurre un evento.
- **Método:** función que pertenece a un valor u objeto (`lista.push(...)`).
- **Motor de JavaScript:** programa del navegador que ejecuta el código (V8, SpiderMonkey, JavaScriptCore).
- **Node.js:** programa que ejecuta JavaScript fuera del navegador, con el motor V8.
- **null:** ausencia de valor puesta a propósito; es lo que devuelve `querySelector` si no encuentra nada.
- **number:** tipo de los números.
- **Objeto:** conjunto de datos con nombre (propiedades) entre llaves.
- **Parámetro:** nombre con el que una función recibe un dato.
- **Plantilla (de texto):** texto entre comillas invertidas que admite `${variable}`.
- **preventDefault:** método del objeto del evento que cancela la acción por defecto del navegador.
- **Propiedad:** dato con nombre de un objeto, accesible con punto.
- **querySelector / querySelectorAll:** métodos de `document` que eligen el primero o todos los elementos que cumplen un selector CSS.
- **Script:** programa corto que acompaña a un documento. De cliente, si lo ejecuta el navegador; de servidor, si lo ejecuta una máquina remota.
- **Selector:** expresión de CSS que indica a qué elementos se aplica una regla; aquí se reutiliza para elegir elementos.
- **Servidor:** máquina que guarda un sitio y responde a las peticiones del navegador.
- **string:** tipo de los textos.
- **style:** propiedad de un elemento para fijar estilos directamente.
- **textContent:** propiedad que lee o escribe el texto de un elemento.
- **toggle:** método de `classList` que añade la clase si no está y la quita si está.
- **TypeScript:** JavaScript con tipos, que se convierte a JavaScript antes de publicarlo.
- **typeof:** operador que devuelve el tipo de un valor.
- **undefined:** valor de una variable sin valor asignado.
- **Variable:** nombre al que se asocia un valor.
- **WebAssembly:** formato binario al que se compilan otros lenguajes y que complementa a JavaScript.
- **XSS:** ataque en el que se logra que una página ejecute código malicioso escrito por un tercero, por ejemplo a través de `innerHTML`.

## Referencias y recursos

- **MDN Web Docs, guía de JavaScript:** developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- **MDN Web Docs, `Document.querySelectorAll()`:** developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll
- **MDN Web Docs, `Element.classList`:** developer.mozilla.org/en-US/docs/Web/API/Element/classList
- **MDN Web Docs, `Node.textContent`:** developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- **MDN Web Docs, `EventTarget.addEventListener()`:** developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener
- **Estándar ECMA-262 (ECMAScript), Ecma International:** ecma-international.org/publications-and-standards/standards/ecma-262/
- **Tabla de compatibilidad de funciones web:** caniuse.com
- **Ejercicios de la unidad:** cuadernillo de ejercicios de la UD4.
