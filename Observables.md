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

