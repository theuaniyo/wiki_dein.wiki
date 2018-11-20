# EN PROCESO

Hay 3 formas de comunicarse entre componentes:

1. Por referencia.

Se utiliza cuando los componentes son independientes.
Por ejemplo un desplegable y el botón para desplegar. 
Normalmente no puede existir el uno sin el otro.

Creamos un componente para abrir y cerrar la barra lateral
(side-bar-toggle) que tendrá la barra lateral como un input,
y al hacer clic en el botón abriremos o cerraremos el componente
side-bar.

`app.component.html`

`<app-side-bar-toggle [sideBar]="sideBar"></app-side-bar-toggle>`
`<app-side-bar #sideBar></app-side-bar>`