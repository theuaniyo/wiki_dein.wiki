# Definición
Permiten el paso de mensajes entre publicador y suscriptor en tu aplicación. Ofrecen beneficios notables sobre otras técnicas para manejar eventos, programación asíncrona y manejar valores múltiples.

Para usar un observable se debe definir una función, pero no se ejecuta hasta que un consumidor se suscribe a éste. Entonces, el consumidor recibe notificaciones hasta que la función se completa o hasta que cancele la suscripción.

Un observable puede enviar cualquier tipo de valor. La API para recibir valores es la misma si se ha enviado de forma síncrona o asíncrona. Por esto, tu aplicación sólo debe preocuparse de suscribirse para obtener valores y cancelarla cuando haya terminado.

# Uso básico
Como publicador, creas una instancia de un observable que define una función suscriptora. Esta es la función que se ejecutará cuando un consumidor llame al método suscribe(). Esta función define como se obtienen o generan los datos o mensajes.

Para ejecutar el observable que has creado, tienes que llamar a su método subscribe() pasándole  un observable. Este es un objeto de JavaScript que define como se manejan las notificaciones que recibe. El método subscribe() devuelve un objeto Subscription que tiene un método unsubscribe(), que hace que deje de recibir notificaciones. Ejemplo:

`    // Crea un observable que recibirá las actualizaciones del geolocalizador
    // Cuando un consumidor se suscriba.
    const locations = new Observable((observer) => {
      // Recibe las respuestas next y error.
      const {next, error} = observer;
      let watchId;
     
      // Proporciona los valores de la geolocalización a publicar
      if ('geolocation' in navigator) {
        watchId = navigator.geolocation.watchPosition(next, error);
      } else {
        error('Geolocation not available');
      }
     
      // Cuando el consumidor cancela la suscripción, limpia los datos para la siguiente suscripción.
      return {unsubscribe() { navigator.geolocation.clearWatch(watchId); }};
    });
     
    // Llama a suscribe() para empezar a recibir actualizaciones.
    const locationsSubscription = locations.subscribe({
      next(position) { console.log('Current Position: ', position); },
      error(msg) { console.log('Error Getting Location: ', msg); }
    });
     
    // Deja de recibir datos después de 10 segundos.
    setTimeout(() => { locationsSubscription.unsubscribe(); }, 10000);`

# Definiendo observers

Son unos objetos usados para interpretar las notificaciones que se reciben de los observables. Con ellos se pueden definir métodos de respuesta. Hay tres tipos de notificaciones:
    • next: Obligatoria. Gestiona cada valor enviado. Puede ser llamado ninguna o más veces.
    • Error: Opcional. Gestiona los errores. Si hay algún error para la ejecución.
    • Complete: Opcional. Espera a que se reciban las notificaciones. Los valores que se retrasen se pueden seguir enviando aunque se complete la ejecución.

# Suscripción

La instancia de un Observable comienza a publicar valores solo cuando alguien se suscribe a él. Esta suscripción se crea llamando al método subscribe() de la instancia, haciendo que el objeto observer reciba las notificaciones.

Este es un ejemplo de como crear y suscribirse a un observable básico, con un objeto observer que muestra en la consola el mensaje que recibe.

    `// Crea un observable simple que envía tres números.
    const myObservable = of(1, 2, 3);
     
    // Crea el objeto observador
    const myObserver = {
      next: x => console.log('El observador a obtenido un valor next: ' + x),
      error: err => console.error('El observador a obtenido un error: ' + err),
      complete: () => console.log('El observador a recibido una notificación completa'),
    };
     
    // Ejecuta con el objeto observador.
    myObservable.subscribe(myObserver);
    // Salida de la consola:
    // El observador a obtenido un valor next: 1
    // El observador a obtenido un valor next: 2
    // El observador a obtenido un valor next: 3
    // El observador a recibido una notificación completa`

El método susbcribe() también acepta la llamada a métodos de respuesta en la misma sentencia, para next, error y complete. Ejemplo:

`myObservable.subscribe(
  x => console.log('El observador a obtenido un valor next: ' + x),
  err => console.error('El observador a obtenido un error: ' + err),
  () => console.log('El observador a recibido una notificación completa')
);`

La función next() puede recibir diferentes tipos de datos dependiendo de lo que necesitemos. Nos referimos a los datos publicados por un obervable como un flujo (stream). Cualquier tipo de dato puede ser representado con un observable, y los valores publicados como un flujo.

# Creando observables

Podemos usar el constructor de Observable para crear un flujo de datos de cualquier tipo. El constructor toma como argumentos la función suscriptora para ejecutarse cuando se llame al método subscribe() del observable. Una función suscriptora recibe un objeto Observer, que publica los valores en el método next() del observador. Ejemplo:

`    // Esta función se inicia cuando se llama al método suscribe()
    function sequenceSubscriber(observer) {
      // Manda sincronizadamente synchronously 1, 2, y 3, y llama al método complete()
      observer.next(1);
      observer.next(2);
      observer.next(3);
      observer.complete();
     
      // La función unsuscribe() no necesita hacer nada aquí
      // porque los valores se mandan sincronizadamente
      return {unsubscribe() {}};
    }
     
    // Crea un nuevo observable que envía la secuencia de arriba
    const sequence = new Observable(sequenceSubscriber);
     
    // Ejecuta el observable e imprime el resultado de cada notificación
    sequence.subscribe({
      next(num) { console.log(num); },
      complete() { console.log('Secuencia finalizada'); }
    });
     
    // Salida de la consola:
    // 1
    // 2
    // 3
    // Secuencia finalizada`

También se puede crear observables que publiquen eventos:

`    function fromEvent(target, eventName) {
      return new Observable((observer) => {
        const handler = (e) => observer.next(e);
     
        // Añade un manejador a la variable target target
        target.addEventListener(eventName, handler);
     
        return () => {
          // Quita el manejador de la variable target
          target.removeEventListener(eventName, handler);
        };
      });
    }`

Ahora se puede usar esta función para crear un observable que publique eventos cuando se pulsen teclas:

`const ESC_KEY = 27;
const nameInput = document.getElementById('name') as HTMLInputElement;

const subscription = fromEvent(nameInput, 'keydown')
  .subscribe((e: KeyboardEvent) => {
    if (e.keyCode === ESC_KEY) {
      nameInput.value = '';
    }
  });`

# Multicasting

Normalmente, un observable crea una ejecución nueva e independiente por cada observador suscrito. Cuando esto pasa, el observable crea un evento manejador que envía valores al observador. Cuando un segundo observador se suscribe, el observable crea un evento nuevo que le envía valores al segundo observador en una línea de ejecución distinta.

En ocasiones, en lugar de comenzar una ejecución independiente por cada suscriptor, es necesario que cada suscripción tome los mismos valores.
El multicasting sirve para transmitir a una lista de suscriptores en una misma ejecución. Con un observable de este tipo, no es necesario registrar mútiples listeners, sino reutilizar el primero y enviar los valores a cada suscriptor.

Cuando se crea un observable, se debe determinar como se quiere usar el observable y si se quiere usar el multicasting para transmitir sus valores o no. Ejemplo:

    `function sequenceSubscriber(observer) {
      const seq = [1, 2, 3];
      let timeoutId;
     
      // Recorrerá un array de números, devolviendo un valor
      // por segundo hasta que llegue al final del array.
      function doSequence(arr, idx) {
        timeoutId = setTimeout(() => {
          observer.next(arr[idx]);
          if (idx === arr.length - 1) {
            observer.complete();
          } else {
            doSequence(arr, ++idx);
          }
        }, 1000);
      }
     
      doSequence(seq, 0);
     
      // Unsubscribe debería limpiar el timeout para parar la ejecución.
      return {unsubscribe() {
        clearTimeout(timeoutId);
      }};
    }
     
    // Crea un nuevo observable que devuelve la secuencia anterior
    const sequence = new Observable(sequenceSubscriber);
     
    sequence.subscribe({
      next(num) { console.log(num); },
      complete() { console.log('Finished sequence'); }
    });
     
    // Salida de la consola:
    // (al segundo): 1
    // (a los 2 segundos): 2
    // (a los 3 segundos): 3
    // (a los 3 segundos): Finished sequence`

Ten en cuenta que si te suscribes dos veces habrá dos flujos distintos, cada uno emitiendo valores cada segundo.

    `// Subscribe inicia el reloj, y emite después de un segundo
    sequence.subscribe({
      next(num) { console.log('1a suscripción: ' + num); },
      complete() { console.log('1a suscripción finalizada.'); }
    });
     
    // Después de medio segundo, se sucribe otra vez.
    setTimeout(() => {
      sequence.subscribe({
        next(num) { console.log('2a suscripción: ' + num); },
        complete() { console.log('2a suscripción finalizada.'); }
      });
    }, 500);
     
    // Logs:
    // (al segundo 1): 1a suscripción: 1
    // (al segundo 1.5): 2a suscripción: 1
    // (al segundo 2): 1a suscripción: 2
    // (al segundo 2.5): 2a suscripción: 2
    // (al segundo 3): 1a suscripción: 3
    // (al segundo 3): 1a suscripción finalizada
    // (al segundo 3.5): 2a suscripción: 3
    // (al segundo 3.5): 2a suscripción finalizada`

Cambiar el observable para que haga multicasting sería de esta manera:

`    function multicastSequenceSubscriber() {
      const seq = [1, 2, 3];
      // Controla a cada observador (uno por cada suscripción activa)
      const observers = [];
      // Un sólo timeoutId porque sólo habrá un conjunto de valores generado.
      let timeoutId;
     
      // Devuelve la función suscriptora (comienza cuando la función
      // subscribe() es llamada).
      return (observer) => {
        observers.push(observer);
        // Cuando es la primera suscripción, comienza la secuencia
        if (observers.length === 1) {
          timeoutId = doSequence({
            next(val) {
              // Itera por los observadores y notifica a todas las suscripciones
              observers.forEach(obs => obs.next(val));
            },
            complete() {
              // Notifica todas las respuestas completadas
              observers.slice(0).forEach(obs => obs.complete());
            }
          }, seq, 0);
        }
     
        return {
          unsubscribe() {
            // Elimina del array del observador para que no sea notificado más
            observers.splice(observers.indexOf(observer), 1);
            // Si no hay más listeners, limpia el timeOut
            if (observers.length === 0) {
              clearTimeout(timeoutId);
            }
          }
        };
      };
    }
     
    // Recorre un array de números, devolviendo un valor
    // por segundo hasta que llega al final.
    function doSequence(observer, arr, idx) {
      return setTimeout(() => {
        observer.next(arr[idx]);
        if (idx === arr.length - 1) {
          observer.complete();
        } else {
          doSequence(observer, arr, ++idx);
        }
      }, 1000);
    }
     
    // Crea un nuevo observable que envía la secuencia anterior
    const multicastSequence = new Observable(multicastSequenceSubscriber());
     
    // Subscribe inicia el reloj, y empiza a emitir después de un segundo
    multicastSequence.subscribe({
      next(num) { console.log('1a suscripción: ' + num); },
      complete() { console.log('1a suscripción finalizada.'); }
    });
     
    // Después de medio segundo, se suscribe otra vez (debería "perder" el primer valor).
    setTimeout(() => {
      multicastSequence.subscribe({
        next(num) { console.log('2a suscripción: ' + num); },
        complete() { console.log('2a suscripción finalizada.'); }
      });
    }, 1500);
     
    // Salida de la consola:
    // (at 1 second): 1a suscripción: 1
    // (at 2 seconds): 1a suscripción: 2
    // (at 2 seconds): 2a suscripción: 2
    // (at 3 seconds): 1a suscripción: 3
    // (at 3 seconds): 1a suscripción finalizada
    // (at 3 seconds): 2a suscripción: 3
    // (at 3 seconds): 2a suscripción finalizada`

Los observables multicasting necesitan más tiempo para prepararse, pero pueden ser útiles para ciertas aplicaciones.

# Manejo de errores

Como los observables producen valores asíncronos, un bloque try/catch no capturará los errores de manera correcta. En su lugar, el manejo de errores se especifica con una respuesta error en el observador. Producir un error también hace que el observable limpie las suscripciones y pare de producir valores, o bien se puede completar llamando a las respuestas complete o error.