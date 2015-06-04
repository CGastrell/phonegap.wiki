Pruebas de audio

## Proyecto

Creamos un proyecto nuevo `prueba15` clonando `templates\jqm`, el cual ya tiene incluido *jQuery* y *jQuery Mobile*:
```
phonegap create prueba15 --id com.coderhouse.prueba15 --name "00 Prueba 15" -src templates\jqm
```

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
