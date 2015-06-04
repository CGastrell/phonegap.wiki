Pruebas de audio

## Proyecto

Continuaremos usando el proyecto `prueba14`

## Plugin(s)

Instalamos el plugin `org.apache.cordova.media`, el cual tiene una dependencia interna del plugin `org.apache.cordova.file` y se instalara automaticamente.
```
cd prueba15
phonegap plugin add org.apache.cordova.media
```

**Nota** en algunos casos donde la conectividad es restringida, la dependencia del plugin puede fallar. Verificar que esten los 2 plugins instalados ejecutando:
```
phonegap plugin list
```
y de no listarse `org.apache.cordova.file`, agregarlo manualmente:
```
phonegap plugin add org.apache.cordova.file
```

## Archivo de prueba
Copiar `intro.mp3` del directorio `resources` al directorio `www` del nuevo proyecto:
```
copy ..\resources\intro.mp3 www\
```

## Debugger + Plugin
Agregamos la llamada al script de debugger en el `<head>` del archivo `index.html`:
```html
<script src="http://DIRECCION_IP:8080/target/target-script-min.js#anonymous"></script>
```
y arrancamos `weinre`:
```
weinre --boundHost -all-
```

Como la idea es probar el debugger y en el mismo proceso ver la funcionalidad del plugin, por el momento no vamos a agregar ningun contenido al HTML. Ejecutamos el proyecto y seguimos desde la consola.

```
phonegap run android
```

Una vez que haya arrancado la aplicacion, iremos a la consola de `weinre`: http://localhost:8080/client/#anonymous

Ahora generaremos 3 funciones en la consola que usaremos con las llamadas a *Media*:
```javascript
ok = function(){console.log('success');console.log(arguments);}
err = function(){console.log('error');console.log(arguments);}
onStatus = function(){console.log('Status change');console.log(arguments);}
```
Estas 3 funciones representan *callbacks* que le pasaremos a la instancia de *Media*

Por ultimo instanciamos *Media* de esta manera:
```javascript
var m = new Media('/android_asset/www/intro.mp3', ok, err, onStatus);
```

## Reproduccion de audio
Para reproducir audio usamos `media.play()`:
```javascript
m.play();
```

En cuanto escuchemos sonido (verificar volumen) podemos ejecutar `m.pause()` o `m.stop()` con sus obvias consecuencias.

### seekTo(ms)
`media.seekTo()` nos permite cambiar la posicion del puntero de reproduccion. El parametro que recibe es en **milisegundos**

### getDuration()
Devuelve la duracion del archivo de audio en **segundos**

### getCurrentPosition(callback, error)
`getCurrentPosition()` es asincronica, por lo que debemos pasarle una funcion donde nos informara la posicion en **segundos**

### setVolume()
Establece el nivel de volumen al reproducir el archivo de audio. Teoricamente es **solo** para el archivo de audio y el resto de los niveles de volumen del dispositivo permanecen sin modificarse (test)

## Grabacion de audio
Grabar audio no es tan simple como reproducirlo. Por defecto el plugin *Media* toma de referencia el directorio raiz del almacenamiento externo (`sdcard`). Esto **no esta documentado** en la pagina del plugin.

### startRecording() / stopRecording()
Para comenzar a grabar debemos instanciar un nuevo *Media*:
```javascript
var rec = new Media('rec1.mp3');
```
Si este archivo no existe el plugin lo creara, y de existir lo abrira.

Para comenzar a grabar usamos `startRecording()`:
```javascript
rec.startRecording();
```
Cuando finalicemos, usaremos `stopRecording()` para detener y guardar el archivo. El archivo se guarda en referencia al raiz del almacenamiento externo. El raiz del almacenamiento externo es una de las rutas que nos ofrece el plugin *File*: `cordova.file.externalRootDirectory`.

Para abrir el archivo habra que invocar otra instancia de *Media* de esta manera:
```javascript
var audio = new Media(cordova.file.externalRootDirectory + 'rec1.mp3');
audio.play();
```

En el [siguiente ejemplo](Audio-progress) usaremos un slider para mostrar el progreso del archivo de audio
