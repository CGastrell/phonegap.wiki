Implementacion de persistencia.

Tomaremos la aplicacion ToDo que hicimos y haremos que almacene nuestra lista.

Para esto, inauguramos la prueba 9:
```
phonegap create prueba9 --id com.coderhouse.prueba9 --name "00 Prueba 9" -src templates\todo
```
o, si quieren usar su propia aplicacion de referencia:
```
phonegap create prueba9 --id com.coderhouse.prueba9 --name "00 Prueba 9" -src prueba8
```

## Implementacion
Para implementar *localStorage* debemos localizar en el codigo donde escribimos la lista y como obtenerla antes de arrancar la aplicacion.

A los efectos practicos, seguiremos almacenando nuestra lista en la variable `todo.list`, pero cada vez que haya un cambio, escribiremos una copia en *localStorage*.

## Inicializacion
##### Inicializacion de paginas
Por cada pagina que definimos, jQuery Mobile emitira un evento de *inicializacion* de esa pagina. De esta forma podemos escuchar el evento y ejecutar rutinas:
```javascript
$('#id-de-pagina').on('pageinit', function() {
//este evento solo se dispara una vez por cada pagina
//por lo que es ideal para tareas de configuracion
});
```
Nuestra aplicacion se inicializa cuando se jQuery inicializa la pagina `#index`. Podemos ver nuestro codigo de inicializacion en estas lineas (alrededor de la linea 44 de `todo.js`):
```javascript
// Inicializar la pagina principal
$('#index').on('pageinit', function() {
    console.log('index.pageinit');
    // If no list is already present, initialize it
    if (!localStorage.todo_list) {
        localStorage.todo_list = "[]";
    }
    // Load the list by parsing the JSON from localStorage
    if(localStorage.todo_list) {
        todo.list = JSON.parse(localStorage.todo_list);
    }
    $('#add').on('click', todo.add);
    $('#task_list').on('click', 'li a', function() {
        todo.selected = $(this).data('task');
    });
    // Refresh the list everytime the page is reloaded
    $('#index').on('pagebeforeshow', todo.refresh_list);
});
```

