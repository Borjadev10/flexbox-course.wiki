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

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDOTYrMcUlUS34Ydr8CE5UfzFfyE29rny_Ng&s)

## * ¿Qué es una función de flecha?
![](https://media.licdn.com/dms/image/C4E12AQEWsgS6AB3Rpw/article-cover_image-shrink_600_2000/0/1538963591165?e=2147483647&v=beta&t=3tfKfnozrWVal71ZCo4KH8PVcUo0ds51iuJYqKjTsNY)


## * ¿Qué es la deconstrucción de variables?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRS-KMyVe4R464rQ_cE9-2qMiaE3--ED2sesA&s)

## * ¿Qué hace el operador de extensión en JS?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZq_FDxj8jleGCeDXaWUdeuD1XGtvc2wG0Vg&s)

## * ¿Qué es la programación orientada a objetos?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKqKIyKa1Ut5Wcyx7662SkRJUnfL47DmI5zQ&s)

## * ¿Qué es una promesa en JS?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJRl2tSwpDQULhmMtIWnc1nmlUkVOZMxeRmg&s)

## * ¿Qué hacen async y await por nosotros?

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9iDs5MQyVnL406SdJQFpc9AFuyGW8uZi0k5g--hEC-_sUBCN5jy8wzulC1r4p4JzMN4U&usqp=CAU)


