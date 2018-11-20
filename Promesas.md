# PROMISE

## ¿Qué es una Promesa?
* Una promesa representa la eventual finalización o fallo de una operación asíncrona y su correspondiente resultado.
* Se utiliza para especificar qué hacer cuando una operación o tarea (no bloqueante) finaliza correctamente o bien falla.
* Cumplen la misma función que los *callbacks* pero con una sintaxis más limpia que hace más cómodo el manejo de errores (sobretodo cuando se producen anidamientos de callbacks).
* Un ejemplo intuitivo donde se puede usar una promesa es en una petición http.

## Cómo crear una promesa
```typescript
// Iniciar ejecución
let miPromesa = new Promise((resolve, reject) => {
  funcion_a_ejecutar()
});
```

## Estados de una promesa
* **Pendiente:** Estado inicial de toda promesa.
* **Completada:** Significa que la operación se ha completado satisfactoriamente.
* **Rechazada:** Significa que la operación falló.

## Resolver o rechazar prematuramente una promesa

A parte de ser parámetros, `resolve` y `reject` son en si mismos funciones. Podemos usarlos para resolver (generando el resultado) o rechazar (indicando el fallo) una promesa de forma inmediata.

```typescript
// Iniciar ejecución
let miPromesa = new Promise((resolve, reject) => {
  //Realizar una operación/tarea asíncrona

  //Resolver o rechazar la promesa inmediatamente en función del resultado
  if (OperacionCompletadaExito) {
    resolve("¡Correcto!");
  } else {
    reject(Error("Hubo un fallo"));
  }
});
```


## Manejar el resultado de una promesa

El método `then` es invocado cuando la promesa es resuelta.
Por el contrario `catch` se invoca cuando una promesa ha fallado.
```typescript
// Para procesar el valor devuelto
miPromesa
  .then((value) => {
      // procesar el resultado aquí
    })
    .catch((error) => {
      // procesar el error
    });
```

## Otros métodos importantes
A continuación se explican dos métodos que usados de la forma correcta son muy potentes.

### Promise.all()
*Ejemplo de caso de uso:*

*Imaginemos que necesitamos rellenar un campo con un valor (resultado) que se calcula como la suma de dos valores (A,B). Supongamos que la información está distribuida y el valor A lo obtenemos consultando en firebase mientras que el valor B lo obtenemos a través de una API REST proporcionada por otro servicio. Ambos valores son promesas en si mismos y para poder calcular y mostrar nuestro campo dependeremos del éxito de ambas. Por lo tanto, si una de las dos falla querremos dejar de esperar por la otra y mostrar el error correspondiente de forma inmediata.*

El método `Promise.all()` acepta un array (o cualquier otro iterable) y devuelve una promesa que finaliza correctamente cuando todas las promesas que la componen finalizan correctamente, y que falla cuando cualquiera de las promesas que la componen fallan.
```typescript
let promise1 = Promise.resolve(3);
let promise2 = 42;
let promise3 = new Promise(function(resolve, reject) {
  setTimeout(resolve, 100, 'foo');
});

Promise.all([promise1, promise2, promise3])
  .then(function(values) {
  //Procesamos el valor una vez que todas las promesas se han completado con éxito
  console.log(values);
  })
  .catch(function(values) {
    console.log("Alguna promesa falló");
  });
```
### Promise.race()
*Ejemplo de caso de uso:*

*Imaginemos la situación de que solo necesitamos recuperar un valor A y con dicho valor rellenar un campo. Pero en este caso por cualquier motivo se tomó la decisión de que hubiese una redundancia en la persistencia de datos. En un diseño de este tipo, tengamos el supuesto:*
* Contamos con dos bases de datos
* No sabemos cuál tarda menos en cada consulta
* De alguna alguna forma nos han asegurado que en las condiciones en que una base de datos falle la otra también fallará, por lo que no nos interesa el resultado de la otra si sabemos que la que ha sido más rápida ha fallado.
* Queremos dejar de esperar en el momento en que una de las dos nos de una respuesta ya se trate de un éxito o un fallo.

El método `Promise.race()` acepta un array (o cualquier otro iterable) y devuelve una promesa que finaliza correctamente o falla cuando cualquiera de las promesas que la componen finalizan o fallan.

```typescript
let promise1 = new Promise(function(resolve, reject) {
    setTimeout(resolve, 500, 'one');
});

let promise2 = new Promise(function(resolve, reject) {
    setTimeout(resolve, 100, 'two');
});

Promise.race([promise1, promise2]).then(function(value) {
  console.log(value);
  /* Ambas finalizan pero promise2 es más rápida y por tanto la promesa generada por Promise.race() no espera a promise1 e imprime el resultado de promise2 */
});
```
*Página de la wiki creada por Jesús Javier Budia Ruiz*