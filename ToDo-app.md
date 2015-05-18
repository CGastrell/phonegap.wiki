Una aplicacion simple de tareas

## Preparacion
Crear un proyecto nuevo, basandose en `templates\jqm`:
```
phonegap create prueba8 --id com.coderhouse.prueba8 --name "00 Prueba 8" -src templates\jqm
```
## Paginas

### Navegacion
La idea del flujo de navegacion es simple:
```
                                      +               
                     Paginas/vistas   |    Rutinas/codigo  
                                      |         
 Input para nueva   +-------------+   |               
 tarea.             |             |   |               
 Listado de         |    index    <-----------+       
 tareas pendientes  |             |   |       |       
                    +-------------+   |       |       
                           |          |       |       
                           |          |       |       
 Click en una tarea +------v------+   |       |       
 muestra pagina     |             |   |   Borrar tarea
 confirmacion:      | confirmacion|   |   seleccionada
 Completada /       |             |   |       |       
 No completada      +-------------+   |       |       
                      |        |      |       |       
                    +-v--------v--+   |       |       
 Mostrar un mensaje |    |        |   |       |       
 alusivo:           |done|not done+-----------+       
 Excelente/Ok...    |    |        |   |               
                    +-------------+   |               
                                      +               
```
Siguiendo ese flujo, nuestras paginas seran:

### Index
Inicialmente solo mostramos un `input` y un boton `Agregar`
```html
<div id="index" data-url="index" data-role="page">
  <div data-role="header">
    <h1>Tareas</h1>
  </div>
  <div data-role="content">
    <form id="task-form" method="GET">
      <div data-role="fieldcontain">
        <input type="text" name="task" id="task" />
      </div>
      <input id="add" type="button" data-icon="plus" value="Agregar" />
    </form>
    <br />
    <ul id="task_list" data-role="listview">
      <li data-role="list-divider">Pendientes</li>
    </ul>
  </div>
</div>
```

### Confirmacion
Las opciones al ver una tarea seran marcarla como completada o no, de cualquier manera borraremos la tarea.
```html
<div id="confirm" data-url="confirm" data-role="page">
  <div data-role="header">
    <h1>Finalizar tarea</h1>
  </div>
  <div data-role="content">
    Marcar esta tarea como
    <br>
    <a class="remove_task" href="#done" data-role="button" data-icon="delete" data-theme="f">Completada</a>
    <a class="remove_task" href="#notdone" data-role="button" data-icon="check" data-theme="g">No completada</a>
    <br>
    <br>
    <a href="#index" data-role="button" data-icon="minus">Cancelar</a>
  </div>
</div>
```
### Completada / No completada
Segun como cerremos una tarea mostraremos una de dos paginas:
```html
<div id="done" data-url="done" data-role="page">
  <div data-role="header">
    <h1>Tareas</h1>
  </div>
  <div data-role="content">
    Excelente!
    <br>
    <br>
    <a href="#index" data-role="button">Volver</a>
  </div>
</div>


<div id="notdone" data-url="notdone" data-role="page">
  <div data-role="header">
    <h1>Tareas</h1>
  </div>
  <div data-role="content">
    Ok...
    <br>
    <br>
    <a href="#index" data-role="button">Volver</a>
  </div>
</div>
```
## Inicializacion de paginas
Por cada pagina que definimos, jQuery Mobile emitira un evento de *inicializacion* de esa pagina. De esta forma podemos escuchar el evento y ejecutar rutinas:
```javascript
$('#id-de-pagina').on('pageinit', function() {
//este evento solo se dispara una vez por cada pagina
//por lo que es ideal para tareas de configuracion
});
```

## Funcionalidad
Usaremos el archivo `www/js/todo.js`. Debemos incluirlo en `index.html`:
```html
<script type="text/javascript" src="js/todo.js"></script>
```
Para el listado de tareas, por el momento, solo usaremos un array. Y para que sea mas ordenado, pondremos la funcionalidad dentro de un objeto.
```javascript
var todo = {};
```
Al objeto le agregaremos metodos y propiedades. En javascript todos los objetos son dinamicos.
```javascript
//inicializamos la lista con un array vacio
todo.list = [];
```

**Agregar tarea**
```javascript
/** Ingresar una nueva tarea */
todo.add = function(event) {
    // leer el valor del input
    var task = $('input').val();
    if (task) {
        // Agregar la tarea al final del array
        todo.list[todo.list.length] = task;
        todo.refresh_list();
        // Limpiar el input
        $('input').val('');
    }
    event.preventDefault();
};
```

**Actualizar lista**

Para actualizar la lista, primero removemos todos los elementos y los volvemos a ingresar con los valores del array (todo.list):
```javascript
/** Re-crear la lista desde los valores del array */
todo.refresh_list = function() {
    var $tasks = $('#task_list'), i;
    // Clear the existing task list
    $tasks.empty();
    if (todo.list.length) {
        // Agregar encabezado
        $tasks.append('<li data-role="list-divider">Pendientes</li>');
        for (var i=0;i<todo.list.length;i++){
            // Agregar cada tarea
            var li = '<li><a data-task-id="' + i
                    + '" href="#confirm">' + todo.list[i] + '</a></li>'
            $tasks.append(li);
        }
    }
    // actualizar el listado
    $tasks.listview('refresh');
};
```