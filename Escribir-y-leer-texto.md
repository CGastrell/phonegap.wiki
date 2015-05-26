Para ver el funcionamiento vamos a hacer 2 pequeñas implementaciones.

## Escribir un archivo de texto

Escribir un archivo de texto es de las tareas mas triviales. Como vimos con `localStorage`, escribir solo texto puede darnos solucion a problemas simples. Luego podremos usar `JSON.stringify` y `JSON.parse` para escribir e interpretar el contenido del archivo para obtener contenido legible desde el codigo.

### Preparacion
Crear un proyecto nuevo e instalar el plugin para este proyecto:
```
phonegap create prueba12 --id com.coderhouse.prueba12 --name "00 Prueba 12" -src templates\galeria
```
### Instalacion
```
cd prueba12
phonegap plugin add org.apache.cordova.file
```

**Nota:** En este proyecto usamos `$.Deferred()`. `Deferred` crea promesas que podemos resolver convenientemente para esperar varios eventos y disparar una unica inicializacion:
```javascript
//creamos una promesa para el evento deviceready
var deviceReady = $.Deferred();
//mobileinit
var jqmReady = $.Deferred();
//document ready
var documentReady = $.Deferred();

//y en cada evento las vamos resolviendo
$(document).on("ready", function() {
  console.log('document is ready');
  documentReady.resolve(); // <-- resolucion 
});

$(document).on("deviceready", function() {
  console.log('device is ready');
  deviceReady.resolve(); // <-- resolucion
});

$(document).on("mobileinit", function () {
  console.log('jQuery mobile is ready');
  jqmReady.resolve(); // <-- resolucion
});

// cuando las 3 estan resuletas, inicializamos
$.when(deviceReady, jqmReady, documentReady).then(init);
```
De esta manera nos aseguramos iniciar toda nuestra funcionalidad cuando las condiciones estan dadas.

La funcion `init()` se ejecutara cuando todos los componentes esten listos:
```javascript
function init() {
  //
  console.log('init');

  // Configuracion de JQM para phonegap
  $.mobile.allowCrossDomainPages = true;
  $.support.cors = true;
  $.mobile.buttonMarkup.hoverDelay = 0;
  $.mobile.pushStateEnabled = false;
  $.mobile.defaultPageTransition = "none";

  //inicializamos la funcion de la camara
  camara.initialize();
  fileApi.initialize();
}
```

El objeto `camara` es el utilizamos previamente para probar la camara. En este proyecto que les paso hay una implementacion simple pero funcional.

Luego crearemos otro objeto para inicializar la funcionalidad de la File API:
```javascript
var fileApi = {
  initialize: function(){
    window.resolveLocalFileSystemURL(cordova.file.externalDataDirectory, fileApi.onDir, fileApi.onError);
  },
  onDir: function(directoryEntry) {
    fileApi.dir = directoryEntry;
  },
  onError: function(err) {
    alert(err.code);
  },
  // continua en el siguiente codeblock
}
```
`resolveLocalFileSystemURL(path, successHandler, errorHandler)` es un metodo que prepara el plugin. Lo que hace es saltearnos la necesidad de invocar un *FileSystem* y directamente resolver una ruta declarada como constante: `cordova.file.externalDirectory`.

**SuccessHandler**:

Si no hubo errores, la funcion `successHandler` se ejecutara recibiendo el *DirectoryEntry* como parametro. En este caso, almacenamos este *DirectoryEntry* dentro de `fileApi` para usarlo luego.

**ErrorHandler**:

Si hubo errores se ejecutara la funcion que proveamos como tercer parametro y esta tendra como argumento un error que podemos verificar para guiarnos. En este caso elevamos un `alert()` como para saber que esta ocurriendo.

