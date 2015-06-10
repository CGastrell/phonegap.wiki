## Duracion

Ni bien se instancia el archivo de audio, las variables `_position` y _`duration` permanecen sin inicializar. Por lo cual, en nuestra inicializacion, no podemos configurar el `<span>` que habiamos ubicado para ese uso.

### Resumen
Despues de varias pruebas encontre que para obtener la duracion 2 cosas tienen que suceder:
  * El archivo debe empezar a reproducirse
  * Al menos una llamada a `getCurrentPosition` debe ejecutarse

Entonces, viendo las herramientas a mano, el unico punto donde podemos interactuar con el archivo de manera condicional es en los cambios de estado: `onStatus`.

Dada la funcion que implementamos como *status* handler podemos ver, cada vez que reproducimos el archivo, esta secuencia en la consola:
```
Status change: starting
Status change: running
```
Es decir, cuando reproducimos el archivo, este pasa por 2 estados: `Media.MEDIA_STARTING` y `Media.MEDIA_RUNNING`.
Vamos a agregar unas lineas de codigo en el caso de `Media.MEDIA_RUNNING`:
```javascript
case Media.MEDIA_RUNNING:
  console.log('Status change: running');
  mediaApi.audio.getCurrentPosition(function(){
    console.log(mediaApi.audio._duration);
    mediaApi.totalTime.text(mediaApi.audio._duration);
  });
break;
```
Con esto logramos que en cuanto empezamos a reproducir el archivo obtengamos la duracion y podamos visualizarla en la interfaz.

Pero para obtener esta informacion ni bien cargamos el archivo, vamos a generar un *falso* play. Es decir, vamos a insertar una propiedad en la instancia `mediaApi.audio`: `mediaApi.audio.initialized`. Si esta propiedad no existe o es `false`, en cuanto obtengamos la duracion vamos a detener la reproduccion:
```javascript
case Media.MEDIA_RUNNING:
  console.log('Status change: running');
  if(!mediaApi.audio.initialized) { // <-- check!
    mediaApi.audio.getCurrentPosition(function(){
      console.log(mediaApi.audio._duration);
      mediaApi.totalTime.text(mediaApi.audio._duration);
      mediaApi.audio.stop(); // <-- STOP!
      mediaApi.audio.initialized = true; // <-- switch
    });
  }
```
Que sucede entonces? La primera vez que reproducimos el archivo no se va a reproducir, estamos usando este *falso play* para amagar y solo conseguir la duracion.

Pero como ahora existe esta condicion tenemos que ajustar la manera en la que cargamos el archivo de audio. Primero vamos a agregar un metodo para cargar archivos:
```javascript
  load: function(path) {
    if(mediaApi.isPlaying) { // <-- check
      mediaApi.stop();
    }
    if(mediaApi.audio) { // <-- check
      mediaApi.audio.release();
    }
    mediaApi.audio = new Media(path, mediaApi.onSuccess, mediaApi.onError, mediaApi.onStatus);
    //falso play
    mediaApi.audio.play(); // <-- play ni bien lo cargamos
    console.log('audio file loaded');
  },
```
Y cambiamos nuestra funcion de inicializacion:
```javascript
  initialize: function() {
    //inicializacion de botones
    $('#play').click(function(e) {
      e.preventDefault();
      mediaApi.play();
    });

    $('#pausa').click(function(e){
      e.preventDefault();
      mediaApi.stop();
    });

    //inicializacion de indicadores de tiempo
    mediaApi.currentTime = $('#currentTime').text(0);
    mediaApi.totalTime = $('#totalTime').text(0);

    //inicializacion de estado de reproduccion
    mediaApi.isPlaying = false;

    //inicializar con mediaApi.load
    mediaApi.load('/android_asset/www/intro.mp3');
  },
```
Probemos esto y luego veremos como [formatear el tiempo de reproduccion y duracion](Format-time)
