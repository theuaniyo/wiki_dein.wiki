# APRENDE LA COMUNICACIÓN ENTRE COMPONENTES EN ANGULAR 6

### Envío del padre al hijo

1. En **app.component.html** añadimos el selector del componente padre.

   `<app-padre></app-padre>`

2. En **padre.componente.html** añadimos el selector del componente hijo y conectamos las variables.

   `<h2>Componente Padre</h2>`
   `<app-hijo [informacion]="myInfo"></app-hijo>`

3. En **padre.component.ts** declaro la variable myinfo.

   `public myInfo:string="Información extra";`

4. En **hijo.component.ts** declaro la variable informacion con el decorador input

   `@Input() informacion:string;`

5. En **hijo.component.html** escribo la variable informacion

   `<p>{{informacion}}</p>`

El resultado es:

<a href="https://imgbb.com/"><img src="https://image.ibb.co/bBXQaV/Captura1.png" alt="Captura1" border="0"></a>


***


### Envío del hijo al padre

1. En hijo.component.ts escribo el decorador output, creamos un EventEmitter y declaramos una variable de tipo string

   ` @Output() myInfo=new EventEmitter;`
   `public datos:string;`
2. En el mismo fichero creamos el metodo pasarinfo que manda un mensaje al padre

   `pasarInfo(event){`
        `console.log('desde el hijo')`
        `this.myInfo.emit({datos:"mensaje al padre"});`
   `}`

3. En padre.component.ts creo el metodo muestrameLaInfo para que muestre por consola el mensaje recibido del hijo

    ` muestrameLaInfo(event){`
      `console.log(event.datos);`
    `}`

4. En hijo.component.html creo un boton que llama al metodo pasar info

    `<button type="button" class="btn btn-success" (click)="pasarInfo($event)">Enviar info</button>`

5. En padre.component.html añado la propiedad myinfo junto al evento muestramelainfo

    `<app-hijo [informacion]="myInfo" (myInfo)="muestrameLaInfo($event)"></app-hijo> `

Resultado:

<a href="https://ibb.co/ibu7NA"><img src="https://preview.ibb.co/dDYOvV/Captura3.png" alt="Captura3" border="0"></a>

REALIZADO POR RUBÉN JESÚS GARZÓN ZAFRA

