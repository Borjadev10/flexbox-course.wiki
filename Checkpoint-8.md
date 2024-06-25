# Borja Gonzalvo Checkpoint8

***

## * ¿Qué tipo de bucles hay en JS?

Un bucle (loop) es forma de hacer que la computadora haga la misma tarea muchas veces, pero con diferentes datos.

En JavaScript es una herramienta que nos permite repetir una serie de instrucciones varias veces sin tener que escribir el mismo código varias veces.
utilizando bucles, podemos  hacer que nuestro código sea más eficiente y fácil de leer, evitando la repetición innecesaria de instrucciones.

Ejemplo de cómo puedes usar un bucle `for` en JavaScript para dar las buenas noches a tus cuatro hijos, que se llaman Carlos, Juan, Eva y Raúl

```javascript
// Lista de nombres de los hijos
let hijos = ["Carlos", "Juan", "Eva", "Raúl"];

// Usar un bucle for para saludar a cada hijo
for (let i = 0; i < hijos.length; i++) {
  console.log("Buenas noches, " + hijos[i]);
}
```

### Explicación

1. **Lista de nombres de los hijos**:
   ```javascript
   let hijos = ["Carlos", "Juan", "Eva", "Raúl"];
   ```
   Creamos un array llamado `hijos` que contiene los nombres de tus cuatro hijos.

2. **Bucle `for`**:
   ```javascript
   for (let i = 0; i < hijos.length; i++) {
     console.log("Buenas noches, " + hijos[i]);
   }
   ```
   - **Inicialización (`let i = 0;`)**: Comenzamos con una variable `i` igual a 0.
   - **Condición (`i < hijos.length;`)**: Continuamos repitiendo mientras `i` sea menor que el número de elementos en el array `hijos`. `hijos.length` devuelve el número de elementos en el array, que en este caso es 4.
   - **Incremento (`i++`)**: Después de cada repetición, aumentamos `i` en 1.
   - **Cuerpo del bucle (`console.log(...)`)**: En cada iteración, mostramos el mensaje "Buenas noches, [nombre]" para el hijo en la posición `i` del array.

### Resultado 

```
Buenas noches, Carlos
Buenas noches, Juan
Buenas noches, Eva
Buenas noches, Raúl
```

Cada nombre en la lista de tus hijos se usa para generar un saludo personalizado de "Buenas noches". Con el bucle `for`, evitamos tener que escribir manualmente cada línea de saludo, haciendo el código más limpio y eficiente.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQjsLSEOgN8wt9dnkAUbemWeQRksAaSOH8ysw&s)

## Tipos de bucles:

#### 1. Bucle `for`

**Descripción**:
- El bucle `for` se utiliza cuando sabes cuántas veces quieres repetir un bloque de código.
- Tiene tres partes principales: inicialización, condición y actualización.

**Sintaxis**:
```javascript
for (inicialización; condición; actualización) {
  // código a ejecutar en cada iteración
}
```

**Ejemplo**:
```javascript
for (let i = 0; i < 5; i++) {
  console.log("Iteración número: " + i);
}
```

**Explicación**:
- `let i = 0;`: Comienza con `i` igual a 0.
- `i < 5;`: Continúa mientras `i` sea menor que 5.
- `i++;`: Incrementa `i` en 1 después de cada iteración.

#### 2. Bucle `while`

**Descripción**:
- El bucle `while` repite un bloque de código mientras una condición sea verdadera.
- Se usa cuando no sabes exactamente cuántas veces se repetirá el código.

**Sintaxis**:
```javascript
while (condición) {
  // código a ejecutar en cada iteración
}
```

**Ejemplo**:
```javascript
let i = 0;
while (i < 5) {
  console.log("Iteración número: " + i);
  i++;
}
```

**Explicación**:
- Comienza con `i` igual a 0.
- Continúa mientras `i` sea menor que 5.
- Incrementa `i` en 1 después de cada iteración.

#### 3. Bucle `do...while`

**Descripción**:
- El bucle `do...while` es similar al `while`, pero garantiza que el bloque de código se ejecute al menos una vez.

**Sintaxis**:
```javascript
do {
  // código a ejecutar en cada iteración
} while (condición);
```

**Ejemplo**:
```javascript
let i = 0;
do {
  console.log("Iteración número: " + i);
  i++;
} while (i < 5);
```

**Explicación**:
- Ejecuta el bloque de código una vez antes de verificar la condición.
- Luego, continúa mientras `i` sea menor que 5.

#### 4. Bucle `for...of`

**Descripción**:
- El bucle `for...of` se usa para iterar sobre elementos de una colección, como un array.

**Sintaxis**:
```javascript
for (variable of iterable) {
  // código a ejecutar en cada iteración
}
```

**Ejemplo**:
```javascript
let amigos = ["Borja", "Carlos", "Raul", "Guille", "Ana"];
for (let amigo of amigos) {
  console.log("Hola, " + amigo);
}
```

**Explicación**:
- Itera sobre cada elemento en el array `amigos`.
- En cada iteración, `amigo` es el elemento actual del array.

### Resumen

- **Bucle `for`**: Ideal para cuando sabes cuántas veces necesitas repetir algo.
- **Bucle `while`**: Bueno para cuando no sabes exactamente cuántas veces se repetirá el código.
- **Bucle `do...while`**: Similar al `while`, pero se asegura de ejecutar el código al menos una vez.
- **Bucle `for...of`**: Perfecto para iterar sobre elementos de una colección como un array.

---

## * ¿Cuáles son las diferencias entre const, let y var?

`const`, `let`, y `var` son tres palabras que en JavaScript, usamos para declarar variables.
Cada una de ellas tiene diferentes usos , ya que no todas son iguales, hay  diferencias importantes en cuanto a su alcance, comportamiento y características.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDOTYrMcUlUS34Ydr8CE5UfzFfyE29rny_Ng&s)


Imagina las variables como caja para almacenar cosas, y con esto en mente, las diferenecias entre ellas serian:


1. **`var` (Caja de toda la vida )**
   - **USo**: En cualquier parte.
   - **Comportamiento al usarlo antes de declararlo**: La caja está allí al principio pero puede estar vacía al abrirla.
   - **Reutilización**: Puedes usar la misma caja muchas veces sin problemas.

   ```javascript
   var miCaja = "juguetes";
   console.log(miCaja); // "juguetes"
   ```

2. **`let` (Caja nueva)**
   - **Uso**: Solo donde la dejemos ubicada.
   - **Comportamiento al usarlo antes de declararlo**: La caja está allí desde el principio pero no puedes abrirla hasta que la pongas en su lugar.
   - **Reutilización**: No puedes poner otra caja nueva en el mismo lugar.

   ```javascript
   let miCajaNueva = "libros";
   console.log(miCajaNueva); // "libros"
   ```

3. **`const` (Caja especial)**
   - **Uso**: Igual que la caja nueva.
   - **Comportamiento al usarlo antes de declararlo**: No puedes abrir la caja hasta que la pongas en su lugar.
   - **Reutilización**: No puedes cambiar lo que hay dentro una vez que la llenas, pero puedes modificar el contenido de una caja más pequeña dentro de esta caja especial.

   ```javascript
   const miCajaEspecial = "peluches";
   console.log(miCajaEspecial); // "peluches"
   ```
Ahora que sabemos el concepto de foma sencilla, pasemos a detallarlo :

#### `var`

- **Alcance (Scope)**:
  - `var` tiene alcance de función o global.
  - Si se declara dentro de una función, es local a esa función.
  - Si se declara fuera de una función, es global.

- **Hoisting**:
  - Las variables declaradas con `var` se elevan (hoisting) al inicio de su contexto, pero no su valor de inicialización.
  - Puedes usar una variable `var` antes de su declaración, pero su valor será `undefined`.

- **Re-declaración**:
  - Se pueden declarar múltiples veces dentro del mismo alcance sin errores.

**Ejemplo**:
```javascript
function example() {
  console.log(x); // undefined
  var x = 10;
  console.log(x); // 10
}
example();
```

#### `let`

- **Alcance (Scope)**:
  - `let` tiene alcance de bloque (bloque delimitado por `{}`).

- **Hoisting**:
  - Las variables declaradas con `let` se elevan al inicio del bloque, pero no se pueden usar antes de su declaración.
  - Intentar usar una variable `let` antes de su declaración resulta en un `ReferenceError`.

- **Re-declaración**:
  - No se pueden declarar múltiples veces dentro del mismo bloque.

**Ejemplo**:
```javascript
function example() {
  // console.log(y); // ReferenceError: y is not defined
  let y = 10;
  console.log(y); // 10
}
example();
```

#### `const`

- **Alcance (Scope)**:
  - `const` tiene alcance de bloque, igual que `let`.

- **Hoisting**:
  - Las variables declaradas con `const` se elevan al inicio del bloque, pero no se pueden usar antes de su declaración.
  - Intentar usar una variable `const` antes de su declaración resulta en un `ReferenceError`.

- **Re-declaración y Asignación**:
  - No se pueden declarar múltiples veces dentro del mismo bloque.
  - Las variables declaradas con `const` deben ser inicializadas en el momento de su declaración.
  - Una vez asignado un valor a una variable `const`, no se puede reasignar.

- **Mutabilidad**:
  - Aunque no se puede reasignar una variable `const`, los objetos y arrays asignados a una `const` pueden ser mutados (modificados internamente).

**Ejemplo**:
```javascript
const z = 10;
console.log(z); // 10
// z = 20; // TypeError: Assignment to constant variable.

const obj = { name: 'John' };
obj.name = 'Jane'; // Esto es permitido
console.log(obj.name); // 'Jane'
```
Estas diferencias son fundamentales para escribir código JavaScript eficiente y libre de errores relacionados con el alcance y la reasignación de variables.


***

## * ¿Qué es una función de flecha?

Una **función de flecha** en JavaScript es una forma  rápida y corta de escribir funciones.
Son una forma moderna y concisa de escribir funciones en JavaScript, haciéndolas más fáciles de leer y mantener.

### Función Tradicional

```javascript
function saludar(nombre) {
  return "Hola, " + nombre;
}
```

### Función de Flecha

Con una función de flecha, puedes escribir lo mismo de una forma más compacta:

```javascript
const saludar = (nombre) => {
  return "Hola, " + nombre;
};
```

Y si solo tienes una línea de código dentro de la función, puedes hacerla aún más corta:

```javascript
const saludar = (nombre) => "Hola, " + nombre;
```

![](https://media.licdn.com/dms/image/C4E12AQEWsgS6AB3Rpw/article-cover_image-shrink_600_2000/0/1538963591165?e=2147483647&v=beta&t=3tfKfnozrWVal71ZCo4KH8PVcUo0ds51iuJYqKjTsNY)

### Ventajas de las Funciones de Flecha

1. **Más cortas y fáciles de leer**: Menos código para escribir y más fácil de entender.
2. **No tienen su propio `this`**: Las funciones de flecha no tienen su propio contexto `this`, lo que significa que heredan el `this` del entorno en el que fueron definidas. Esto puede ayudar a evitar errores en ciertos casos.

### Ejemplo de Función de Flecha

#### Tradicional

```javascript
function sumar(a, b) {
  return a + b;
}
console.log(sumar(2, 3)); // 5
```

#### Flecha

```javascript
const sumar = (a, b) => a + b;
console.log(sumar(2, 3)); // 5
```

### Uso en una Aplicación Real

Imagina que tienes una lista de números y quieres crear una nueva lista donde cada número sea el doble del original. Puedes usar una función de flecha para hacerlo:

```javascript
let numeros = [1, 2, 3, 4, 5];

// Usando una función de flecha para mapear cada número al doble de su valor
let dobles = numeros.map(numero => numero * 2);

console.log(dobles); // [2, 4, 6, 8, 10]
```

***

## * ¿Qué es la deconstrucción de variables?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRS-KMyVe4R464rQ_cE9-2qMiaE3--ED2sesA&s)

La desestructuración de variables en JavaScript es una forma de extraer valores de arrays u objetos y asignarlos a variables de manera más concisa y legible. 
Imagina que tienes una caja con varios compartimentos (un objeto) o una lista de cosas (un array) y quieres sacar algunos elementos específicos para usarlos. En lugar de sacar cada cosa una por una de manera manual, puedes hacerlo de una vez usando la desestructuración.

### Desestructuración de Arrays

En lugar de acceder a cada elemento de un array uno por uno, puedes extraer varios elementos al mismo tiempo.

#### Sin Desestructuración

```javascript
let numeros = [1, 2, 3];
let uno = numeros[0];
let dos = numeros[1];
let tres = numeros[2];

console.log(uno, dos, tres); // 1 2 3
```

#### Con Desestructuración

```javascript
let numeros = [1, 2, 3];
let [uno, dos, tres] = numeros;

console.log(uno, dos, tres); // 1 2 3
```

### Desestructuración de Objetos

Puedes extraer propiedades de un objeto de una manera más directa y clara.

#### Sin Desestructuración

```javascript
let persona = { nombre: "Juan", edad: 30, ciudad: "Madrid" };
let nombre = persona.nombre;
let edad = persona.edad;
let ciudad = persona.ciudad;

console.log(nombre, edad, ciudad); // Juan 30 Madrid
```

#### Con Desestructuración

```javascript
let persona = { nombre: "Borja", edad: 43, ciudad: "Madrid" };
let { nombre, edad, ciudad } = persona;

console.log(nombre, edad, ciudad); // Borja 43 Madrid
```

### Ventajas de la Desestructuración

1. **Código más limpio y legible**: La desestructuración hace que tu código sea más fácil de leer y entender.
2. **Menos código repetitivo**: No necesitas escribir el nombre del array o del objeto varias veces.
3. **Asignación rápida**: Puedes extraer múltiples valores o propiedades en una sola línea.

### Desestructuración con Valores Predeterminados

Puedes asignar valores predeterminados en caso de que el valor no exista en el array o el objeto.

#### Ejemplo con Arrays

```javascript
let numeros = [1];
let [uno, dos = 2, tres = 3] = numeros;

console.log(uno, dos, tres); // 1 2 3
```

#### Ejemplo con Objetos

```javascript
let persona = { nombre: "Juan" };
let { nombre, edad = 30, ciudad = "Desconocida" } = persona;

console.log(nombre, edad, ciudad); // Juan 30 Desconocida
```

### Resumen

- **Desestructuración de Arrays**: Permite extraer valores de un array en una sola línea.
- **Desestructuración de Objetos**: Permite extraer propiedades de un objeto en una sola línea.
- **Ventajas**: Hace el código más limpio, legible y menos repetitivo.
- **Valores Predeterminados**: Puedes asignar valores predeterminados si los valores no existen.

La desestructuración es una herramienta poderosa en JavaScript que simplifica la extracción de datos y hace tu código más eficiente y fácil de leer.

***


## * ¿Qué hace el operador de extensión en JS?

Imagina que tienes un saco de caramelos, necesitras vaciar ese saco y extender todos los caramelos en una mesa, para que puedas verlos todos a la vez. Para poder hacer esa tarea , tenemos una herramienta en JavaScript que se llama **operador de extensión**.

El operador de extensión (`...`) es una herramienta en JavaScript que te permite vaciar bolsas y cajas (listas y objetos) para combinar sus contenidos de manera sencilla y rápida. Es como extender todo lo que hay dentro para verlo o usarlo en un nuevo lugar.

El operador de extensión se ve así: `...`


![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZq_FDxj8jleGCeDXaWUdeuD1XGtvc2wG0Vg&s)

### ¿Qué Puede Hacer el Operador de Extensión?

#### 1. Extender Listas (Arrays)

Imagina que tienes dos bolsas de caramelos y quieres combinarlas en una sola bolsa.

**Sin el operador de extensión**:

```javascript
let bolsa1 = [1, 2, 3];
let bolsa2 = [4, 5, 6];
let bolsaCombinada = bolsa1.concat(bolsa2);

console.log(bolsaCombinada); // [1, 2, 3, 4, 5, 6]
```

**Con el operador de extensión**:

```javascript
let bolsa1 = [1, 2, 3];
let bolsa2 = [4, 5, 6];
let bolsaCombinada = [...bolsa1, ...bolsa2];

console.log(bolsaCombinada); // [1, 2, 3, 4, 5, 6]
```

Con `...bolsa1` y `...bolsa2`, estamos vaciando cada bolsa y poniendo todos los caramelos en una nueva bolsa.

#### 2. Copiar Listas (Arrays)

Si tienes una bolsa de caramelos y quieres hacer una copia exacta de esa bolsa:

```javascript
let bolsaOriginal = [1, 2, 3];
let bolsaCopia = [...bolsaOriginal];

console.log(bolsaCopia); // [1, 2, 3]
```

La `...` extiende todos los caramelos de la bolsa original a una nueva bolsa.

#### 3. Extender Objetos

Imagina que tienes dos cajas de juguetes y quieres combinarlas en una sola caja.

**Sin el operador de extensión**:

```javascript
let caja1 = { a: 1, b: 2 };
let caja2 = { c: 3, d: 4 };
let cajaCombinada = Object.assign({}, caja1, caja2);

console.log(cajaCombinada); // { a: 1, b: 2, c: 3, d: 4 }
```

**Con el operador de extensión**:

```javascript
let caja1 = { a: 1, b: 2 };
let caja2 = { c: 3, d: 4 };
let cajaCombinada = { ...caja1, ...caja2 };

console.log(cajaCombinada); // { a: 1, b: 2, c: 3, d: 4 }
```

Con `...caja1` y `...caja2`, estamos vaciando cada caja y poniendo todos los juguetes en una nueva caja.

### Resumen

- **Listas (Arrays)**: Combinar, copiar y extender elementos de listas.
- **Objetos**: Combinar y copiar propiedades de objetos.


***


## * ¿Qué es la programación orientada a objetos?

La programación orientada a objetos facilita la organización y gestión del código, haciendo que sea más fácil de entender, reutilizar y mantener.

Imagina que estás jugando con juguetes y cada juguete tiene sus propias características y cosas que puede hacer. Por ejemplo, tienes un coche de juguete que puede ser rojo, tener cuatro ruedas y puede moverse hacia adelante. También tienes una muñeca que puede ser rubia, tener un vestido azul y puede decir "hola".

La programación orientada a objetos (POO) es un paradigma de programación basado en el concepto de "objetos". Estos objetos pueden contener datos, en forma de campos (a menudo conocidos como atributos o propiedades), y código, en forma de procedimientos (a menudo conocidos como métodos).

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKqKIyKa1Ut5Wcyx7662SkRJUnfL47DmI5zQ&s)


En programación orientada a objetos (POO), creamos **objetos** que son como esos juguetes. Cada objeto tiene:

1. **Propiedades** (características): Como el color del coche o el vestido de la muñeca.
2. **Métodos** (acciones): Como moverse hacia adelante o decir "hola".

### Ejemplo

#### Coche de Juguete

- **Propiedades**: Color (rojo), número de ruedas (cuatro).
- **Métodos**: Moverse hacia adelante, girar.

#### Muñeca

- **Propiedades**: Color de pelo (rubio), color de vestido (azul).
- **Métodos**: Decir "hola", caminar.


```javascript
// Crear un coche
let coche = {
  color: 'rojo',
  ruedas: 4,
  moverse: function() {
    console.log('El coche se está moviendo');
  }
};

// Crear una muñeca
let muneca = {
  colorPelo: 'rubio',
  colorVestido: 'azul',
  decirHola: function() {
    console.log('Hola');
  }
};

// Usar los objetos
console.log(coche.color); // rojo
coche.moverse(); // El coche se está moviendo

console.log(muneca.colorPelo); // rubio
muneca.decirHola(); // Hola
```

### Resumen

- **Clases**: Planos para crear objetos.
- **Objetos**: Instancias de clases.
- **Herencia**: Permite que una clase nueva tome prestadas propiedades y métodos de una clase existente.
- **Encapsulamiento**: Oculta detalles internos y expone solo lo necesario.
- **Polimorfismo**: Permite que los objetos de diferentes clases sean tratados de manera uniforme.

***


## * ¿Qué es una promesa en JS?


Imagina que llamas a tu mejor amigo para pedirle un favor: comprar unas entradas para el cine. Tu amigo te dice que lo hará, pero no puede hacerlo de inmediato porque está ocupado. Te promete que lo hará más tarde. Esta es la idea básica detrás de una **promesa** en JavaScript.

En JavaScript, una **promesa** es algo que representa un valor que puede estar disponible ahora, en el futuro, o nunca. Es una forma de manejar tareas asincrónicas (tareas que toman tiempo) sin bloquear el resto del código.

Las promesas son útiles para manejar operaciones que toman tiempo, como descargas, lecturas de archivos o consultas a bases de datos, de una manera más limpia y manejable.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJRl2tSwpDQULhmMtIWnc1nmlUkVOZMxeRmg&s)


#### Ejemplo 

Imagina que tienes que hacer una tarea que toma tiempo, como descargar un archivo de Internet.

```javascript
let descargarArchivo = new Promise((resolve, reject) => {
  // Simulamos una descarga con un tiempo de espera
  setTimeout(() => {
    let exito = true; // Simulamos que la descarga fue exitosa
    if (exito) {
      resolve("Archivo descargado con éxito");
    } else {
      reject("Error al descargar el archivo");
    }
  }, 3000); // 3000 milisegundos = 3 segundos
});
```

### ¿Qué Significan `resolve` y `reject`?

- **`resolve`**: Se llama cuando la tarea se completa exitosamente. Es como decir "Sí, conseguí las entradas".
- **`reject`**: Se llama cuando algo sale mal. Es como decir "No pude conseguir las entradas".

### Usando una Promesa

Para usar una promesa, puedes usar los métodos `.then` y `.catch`.

```javascript
descargarArchivo
  .then(mensaje => {
    console.log(mensaje); // Esto se ejecuta si la promesa se resuelve
  })
  .catch(error => {
    console.log(error); // Esto se ejecuta si la promesa se rechaza
  });
```

### Resumen

1. **Promesa**: Representa una tarea que se completará en el futuro.
2. **`resolve`**: Llama cuando la tarea se completa con éxito.
3. **`reject`**: Llama cuando algo sale mal.
4. **`.then`**: Define lo que se debe hacer cuando la promesa se resuelve.
5. **`.catch`**: Define lo que se debe hacer cuando la promesa se rechaza.

### Estado de las Promesas

Una promesa tiene tres estados:

1. **Pendiente (Pending)**: El estado inicial, antes de que la operación asincrónica haya completado o fallado.
2. **Cumplida (Fulfilled)**: La operación se completó con éxito y se tiene un valor resultante.
3. **Rechazada (Rejected)**: La operación falló y se tiene un motivo o razón del fallo.

### Encadenamiento de Promesas

Las promesas se pueden encadenar, lo que permite manejar secuencias de operaciones asincrónicas de manera ordenada.

#### Ejemplo de Encadenamiento

```javascript
miPromesa
  .then(resultado => {
    console.log(resultado); // "Operación exitosa"
    return "Siguiente operación";
  })
  .then(resultado2 => {
    console.log(resultado2); // "Siguiente operación"
  })
  .catch(error => {
    console.error(error); // "Ocurrió un error"
  });
```

### Métodos Útiles para Promesas

- **`Promise.all`**: Espera a que todas las promesas en un array se cumplan y devuelve una nueva promesa con los resultados. Si alguna promesa se rechaza, se rechaza la promesa resultante.

```javascript
let promesa1 = Promise.resolve(3);
let promesa2 = 42;
let promesa3 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, 'foo');
});

Promise.all([promesa1, promesa2, promesa3]).then(values => {
  console.log(values); // [3, 42, "foo"]
});
```

- **`Promise.race`**: Devuelve una promesa que se cumple o se rechaza tan pronto como una de las promesas en el array se cumpla o se rechace.

```javascript
let promesaA = new Promise((resolve, reject) => {
  setTimeout(resolve, 500, 'uno');
});

let promesaB = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, 'dos');
});

Promise.race([promesaA, promesaB]).then(value => {
  console.log(value); // "dos"
});
```

***

## * ¿Qué hacen async y await por nosotros?

`async` y `await` son dos palabras clave en JavaScript que se utilizan para trabajar con funciones asincrónicas de una manera más fácil y legible, permiten manejar promesas de una manera similar a la programación síncrona.


#### `async`

Cuando añades `async` antes de una función, esta función automáticamente devuelve una promesa. Podemos pensar en `async` como una manera de decir "esta función hará algo que tomará tiempo, pero no te preocupes, te avisaré cuando termine".

```javascript
async function miFuncion() {
  return "Hola, Mundo!";
}

miFuncion().then(mensaje => console.log(mensaje)); // "Hola, Mundo!"
```

#### `await`

`await` solo puede ser usado dentro de una función `async`. Lo que hace es pausar la ejecución de la función hasta que la promesa se resuelva (cumpla) o se rechace. Es como decir "espera aquí hasta que esto termine".

```javascript
async function miFuncion() {
  let promesa = new Promise((resolve, reject) => {
    setTimeout(() => resolve("¡Listo!"), 2000);
  });

  let resultado = await promesa;
  console.log(resultado); // "¡Listo!" (después de 2 segundos)
}

miFuncion();
```

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9iDs5MQyVnL406SdJQFpc9AFuyGW8uZi0k5g--hEC-_sUBCN5jy8wzulC1r4p4JzMN4U&usqp=CAU)

#### Funciones `async`

Una función declarada con `async` siempre devuelve una promesa. Si la función devuelve un valor, `async` lo envuelve en una promesa resuelta automáticamente. Si la función lanza una excepción o devuelve una promesa rechazada, la promesa devuelta por la función `async` será rechazada con ese motivo.

```javascript
async function miFuncion() {
  return "Hola!";
}

miFuncion().then(valor => console.log(valor)); // "Hola!"
```

Equivalente a:

```javascript
function miFuncion() {
  return Promise.resolve("Hola!");
}

miFuncion().then(valor => console.log(valor)); // "Hola!"
```

#### El Operador `await`

`await` solo puede ser usado dentro de una función `async`. Se utiliza para esperar una promesa. `await` pausa la ejecución de la función `async` y espera a que la promesa se resuelva. Luego devuelve el valor resuelto. Si la promesa es rechazada, `await` lanza la excepción rechazada.

```javascript
async function miFuncion() {
  let promesa = new Promise((resolve, reject) => {
    setTimeout(() => resolve("¡Hecho!"), 2000);
  });

  let resultado = await promesa; // Espera 2 segundos
  console.log(resultado); // "¡Hecho!"
}

miFuncion();
```

### Ejemplo Completo

Supongamos que queremos obtener datos de una API. Sin `async`/`await`, usaríamos promesas y `.then`:

```javascript
function obtenerDatos() {
  fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => {
      console.log(data);
    })
    .catch(error => {
      console.error("Error:", error);
    });
}

obtenerDatos();
```

Con `async`/`await`, el código es más legible y fácil de seguir:

```javascript
async function obtenerDatos() {
  try {
    let response = await fetch('https://api.example.com/data');
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}

obtenerDatos();
```

El uso de `async` y `await` en JavaScript ofrece varias ventajas, especialmente en términos de legibilidad y manejabilidad del código asincrónico.

Las principales ventajas son:

### 1. Legibilidad y Sencillez

**Antes** (con promesas y `.then`):

```javascript
function obtenerDatos() {
  fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => {
      console.log(data);
    })
    .catch(error => {
      console.error("Error:", error);
    });
}
```

**Después** (con `async`/`await`):

```javascript
async function obtenerDatos() {
  try {
    let response = await fetch('https://api.example.com/data');
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

Con `async` y `await`, el código se parece más a la programación síncrona, lo que lo hace más fácil de leer y seguir.

### 2. Manejo de Errores Más Limpio

Cuando usas `async` y `await`, puedes manejar errores utilizando `try` y `catch`, lo que resulta en un manejo de errores más claro y estructurado:

```javascript
async function obtenerDatos() {
  try {
    let response = await fetch('https://api.example.com/data');
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

Comparado con el método tradicional de promesas:

```javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error("Error:", error);
  });
```

### 3. Reducción de la Anidación

El uso de `async` y `await` reduce la necesidad de anidar múltiples `.then` dentro de promesas, evitando el "callback hell":

**Con múltiples promesas anidadas**:

```javascript
fetch('https://api.example.com/data1')
  .then(response => response.json())
  .then(data1 => {
    return fetch('https://api.example.com/data2');
  })
  .then(response => response.json())
  .then(data2 => {
    console.log(data1, data2);
  })
  .catch(error => {
    console.error("Error:", error);
  });
```

**Con `async` y `await`**:

```javascript
async function obtenerDatos() {
  try {
    let response1 = await fetch('https://api.example.com/data1');
    let data1 = await response1.json();
    let response2 = await fetch('https://api.example.com/data2');
    let data2 = await response2.json();
    console.log(data1, data2);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

### 4. Composición de Funciones Asincrónicas

Puedes componer funciones asincrónicas de una manera más natural:

```javascript
async function obtenerDatosDeUsuario() {
  let response = await fetch('https://api.example.com/user');
  return await response.json();
}

async function obtenerPostsDeUsuario(usuarioId) {
  let response = await fetch(`https://api.example.com/posts?userId=${usuarioId}`);
  return await response.json();
}

async function mostrarDatos() {
  try {
    let usuario = await obtenerDatosDeUsuario();
    let posts = await obtenerPostsDeUsuario(usuario.id);
    console.log(usuario, posts);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

### 5. Mejor Integración con Código Síncrono

El flujo del código se detiene en los puntos de `await` y reanuda cuando la promesa se resuelve, lo que hace que el código se ejecute de manera más predecible:

```javascript
async function tareaLarga() {
  console.log('Inicio de la tarea larga');
  await new Promise(resolve => setTimeout(resolve, 2000)); // Espera 2 segundos
  console.log('Fin de la tarea larga');
}

async function main() {
  console.log('Antes de la tarea larga');
  await tareaLarga();
  console.log('Después de la tarea larga');
}

main();
```

***





