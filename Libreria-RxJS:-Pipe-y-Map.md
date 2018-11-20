## Libreria RxJS
La librería RxJS proporciona una implementación del tipo Observable. Esta biblioteca, proporciona funciones de utilidad para crear y trabajar con observables. Esta funciones se pueden usar para:
- Asignar valores a diferentes tipos.
- Filtrando flijos.
- Componer múltiples transmisiones.

Cuando utilizamos el objeto observable y los importamos:

`import {Observable} from ‘rxjs/Observable’;`

Puede que tengamos un error a la hora de hacer peticiones, incluso no nos podemos dar cuenta ya que este error solo aparecerá en la consola. Este error indica que nos falta la librería rxjs-compact.
Si nos aparece este error o nos muestra en la consola algo referido al observable tendremos que  utilizar el siguiente comando:

`npm install --save rxjs-compat`

Al instalar este paquete ya no tendremos más este problema ya que suele ocurrir bastante este error.

Cuando usemos el modulo HttpModule, puede que genere algún fallo la librería map. Así que, habrá que importarla de la siguiente manera:

`import{map} from ‘rxjs/operators’;`

Y se usará de la siguiente manera:

`.pipe(map(res=>res.json()));`

## Pipe y Map

Los datos devueltos raramente vienen en el formato preciso para usar en la vista. Recordemos que HttpClient no devuelve los datos tal cual sino un stream de estados de dichos datos. La manipulación será sobre el stream, no directamente sobre los datos. 

Aquí es donde aparece el método Pipe. Este método contiene una serie de operadores predefinidos que manipulan los estados observados.
El operador más utilizado de este metodo es map, este operador recibe una función callBack que será invocada ante cada dato recibido. Esta función tienen que retornar un valor para sustituir al actual.

`import { Observable } from 'rxjs';`

`import { map } from 'rxjs/operators';`
` public ngOnInit() {

    this.carLinks$ = 

      this.cars.getCars$()

      .pipe(

        map(

          (cars: Car[]): Link[] => 

            cars.map(this.getLinkFromCar)

        )

      );

  }`

