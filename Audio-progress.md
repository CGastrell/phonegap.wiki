Continuando con el ejercicio anterior, ahora el objetivo sera crear una mini interfaz de usuario para reproducir el archivo de audio y poder ver su duracion y en que *segundo* se encuentra.

## Html
En el `HTML` necesitaremos 2 botones: play y pausa. Tambien necesitaremos 2 lugares donde mostrar texto: tiempo de reproduccion actual y duracion total del archivo.


Modifiquemos el archivo `index.html` para agregar, dentro del `div data-role="content"`, un tag `<p>` con 2 `<span>` dentro. Para poder identificarlos luego le daremos `id`s a los `<span>`:
```html
<div data-role="content">
  <p>
    <span id="currentTime">0</span> / <span id="totalTime">0</span>
  </p>
</div>
```

Debajo del `<p>` (el que contiene los `<span>`) colocaremos 2 botones:
```html
<a href="#" id="play" class="ui-btn ui-btn-b ui-icon-audio ui-btn-icon-right">Play()</a>
<a href="#" id="play" class="ui-btn ui-btn-b ui-icon-delete ui-btn-icon-right">Pausa()</a>
```

Modelo terminado:
```html
<p>
  <span id="currentTime"></span> / <span id="totalTime"></span>
</p>
<a href="#" id="play" class="ui-btn ui-btn-b ui-icon-audio ui-btn-icon-top">Play()</a>
<a href="#" id="pausa" class="ui-btn ui-btn-b ui-icon-delete ui-btn-icon-top">Pausa()</a>
```

El script para el debugger ya deberia estar incluido, verificar.

## Javascript
En el codigo necesitamos:
  * Instanciar *Media* con nuestro archivo demo `/android_asset/www/intro.mp3`
  * Tener las funciones onError, onSuccess y onStatus para poder tener mas control, podemos usar las de antes.
  * Tener alguna variable que nos indique si el archivo esta en *play* o no
  * Asignar la funcionalidad al boton `#play` para reproducir el archivo

En el archivo `js/index.js` ya tenemos la rutina de inicializacion en la funcion `init()`. Creamos otro objeto donde ponemos nuestra `mediaApi`

```javascript
var mediaApi = {
  initialize: function() {
    //asignamos una instancia de Media a mediaApi.audio
    mediaApi.audio = new Media('/android_asset/www/intro.mp3', mediaApi.onSuccess, mediaApi.onError, mediaApi.onStatus);

    //inicializacion de botones
    $('#play').on('click', function(e) {
      console.log('play button clicked');
      e.preventDefault();
      mediaApi.audio.play();
    });
    $('#pausa').on('click', function(e) {
      console.log('play button clicked');
      e.preventDefault();
      mediaApi.audio.pause();
    });
  },
  //a partir de aca son los handlers/calllbacks
  //de success, status y error.
  onSuccess: function(){
    console.log('media success handler');
  },
  onStatus: function(status) {
    switch(status) {
      case Media.MEDIA_NONE: console.log('Status change: idle');
      break;
      case Media.MEDIA_STARTING: console.log('Status change: starting');
      break;
      case Media.MEDIA_RUNNING: console.log('Status change: running');
      break;
      case Media.MEDIA_PAUSED: console.log('Status change: paused');
      break;
      case Media.MEDIA_STOPPED: console.log('Status change: stopped');
      break;
      default: console.log('unknown status');
    }
  },
  onError: function(err) {
    console.log('Error');
    console.log(err);
  }
}
```

### Handlers
En el codigo tenemos 3 handlers: `mediaApi.onSuccess`, `mediaApi.onStatus` y `mediaApi.onError`. `onSuccess` se supone que se ejecuta cuando el archivo de audio se carga, indicando si hubo algun error o no. Actualmente, basandonos en este ejercicio, vemos que nunca se ejecuta.

`onError` se ejecutara cuando exista algun error, y lo unico que estamos haciendo al respecto es mostrar en la consola cual fue el error.

`onStatus` se ejecuta cada vez que el archivo *Media* cambia de estado segun las variables que nos proporciona el plugin. La funcion recibe el estado al cual se ha pasado en forma de un numero entero. Gracias a la documentacion sabemos que representan cada uno de estos numeros, entonces hacemos un `switch` en base al estado y escribimos a la consola correspondientemente:
```javascript
  onStatus: function(status) {
    switch(status) {
      case Media.MEDIA_NONE: console.log('Status change: idle');
      break;
      case Media.MEDIA_STARTING: console.log('Status change: starting');
      break;
      case Media.MEDIA_RUNNING: console.log('Status change: running');
      break;
      case Media.MEDIA_PAUSED: console.log('Status change: paused');
      break;
      case Media.MEDIA_STOPPED: console.log('Status change: stopped');
      break;
      default: console.log('unknown status');
    }
  },
```

Eso nos deja con un caso simple. Probemoslo y controlemos con el debugger que todo este en orden.

-----------------


## Play y Pausa
Vamos a darle un poco mas de funcionalidad al boton. Obviamente queremos poder pausar si queremos.
Ahora necesitamos que al apretar el boton podamos saber si ya estamos reproduciendo el archivo o no. La funcion del boton queda algo asi:
```javascript
$('#play').on('click', function(e) {
  e.preventDefault();
  if(!mediaApi.isPlaying) {
    $(this).text('Pause()')
      .removeClass('ui-icon-audio')
      .addClass('ui-icon-forbidden');
    mediaApi.playDemo();
  }else{
    $(this).text('Play()')
      .removeClass('ui-icon-forbidden')
      .addClass('ui-icon-audio');
    mediaApi.stopDemo();
  }
});
```

Ahora sabemos que necesitamos 2 funciones mas: `mediaApi.playDemo()` y `mediaApi.stopDemo()`. Por que? Porque tenemos que controlar la variable `isPlaying` que agregamos para poder saber que hacer con el boton. Agregamos las funciones:
```javascript
  stopDemo: function() {
    mediaApi.isPlaying = false;
    mediaApi.demo.pause();
  },
  playDemo: function() {
    mediaApi.isPlaying = true;
    mediaApi.demo.play();
  }
```
*No se olviden las comas*

A esta altura ya deberiamos tener algo presentable. Eso o no anda nada.

## Timer
Por ultimo queremos ver un timer con el segundero del tiempo de reproduccion. El plugin *Media* lamentablemente no maneja eventos, los cuales podriamos usar para accionar en consecuencia. Eso nos obliga a tener que *preguntar* por intervalos a nuestro archivo demo en que posicion estamos: `getCurrentPosition()`.

Primero el intervalo. `setInterval()` sirve perfecto a estos casos donde vamos a realizar una tarea repetitiva hasta que no la necesitemos mas. El primer parametro de `setInterval` es la funcion que vamos a ejecutar en cada intervalo. El segundo es, propiamente, el intervalo expresado en milisegundos.

Entonces las funciones de `playDemo` y `stopDemo` quedan asi:
```javascript
  stopDemo: function() {
    //cuando detengo la reproduccion
    //no necesito actualizar mas, limpio
    //el intervalo para q no siga ejecutando
    clearInterval(mediaApi.interval);
    mediaApi.isPlaying = false;
    mediaApi.demo.pause();
  },
  playDemo: function() {
    mediaApi.interval = setInterval(function(){
      mediaApi.demo.getCurrentPosition(function(t){
        if(t < 0 && mediaApi.interval) {
          clearInterval(mediaApi.interval);
          return;
        }
        $('h3').text( ((t * 100) << 0) / 100 );
      })
    },40);
    mediaApi.isPlaying = true;
    mediaApi.demo.play();
  }
```