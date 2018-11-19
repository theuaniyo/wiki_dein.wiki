# Observables
Permiten el paso de mensajes entre publicador y suscriptor en tu aplicación. Ofrecen beneficios notables sobre otras técnicas para manejar eventos, programación asíncrona y manejar valores múltiples.

Para usar un observable se debe definir una función, pero no se ejecuta hasta que un consumidor se suscribe a éste. Entonces, el consumidor recibe notificaciones hasta que la función se completa o hasta que cancele la suscripción.

Un observable puede enviar cualquier tipo de valor. La API para recibir valores es la misma si se ha enviado de forma síncrona o asíncrona. Por esto, tu aplicación sólo debe preocuparse de suscribirse para obtener valores y cancelarla cuando haya terminado.

## Uso básico
Como publicador, creas una instancia de un observable que define una función suscriptora. Esta es la función que se ejecutará cuando un consumidor llame al método suscribe(). Esta función define como se obtienen o generan los datos o mensajes.

