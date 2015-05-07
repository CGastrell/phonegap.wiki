Con lo visto hasta ahora, el siguiente ejercicio es para crear una aplicacion que:

  * Incorpore jQuery Mobile
  * Utilice los plugins:
    * org.apache.cordova.device
    * org.apache.cordova.vibration
    * org.apache.cordova.battery-status
  * Contenga una pagina por cada plugin
  * Demo de cada plugin en cada pagina
  * Pueda navegarse entre las paginas

## Preparacion

Crear un proyecto
```
phonegap create prueba5 --name "00 Prueba 5" -src templates\blank
```

Instalar los plugins
```
cd prueba5
phonegap plugin add ..\templates\org.apache.cordova.device
phonegap plugin add ..\templates\org.apache.cordova.vibration
phonegap plugin add ..\templates\org.apache.cordova.battery-status
```

Preparar el `footer` en `home` para que contenga navegacion hacia todas las paginas
```html
<div data-role="navbar" data-iconpos="top">
  <ul>
    <li><a href="#home" data-icon="home" class="ui-btn-active ui-state-persist">Home</a></li>
    <li><a href="#device" data-icon="star" class="">Device</a></li>
    <li><a href="#vibration" data-icon="star" class="">Vibration</a></li>
    <li><a href="#battery" data-icon="star" class="">Battery</a></li>
  </ul>
</div>
```
Las clases `.ui-btn-active` y `ui-state-persist` se utilizan en el vinculo de la pagina en que se halla.

## Pagina Device
  * Duplicar la pagina `home`
  * Modificar el contenido del `div data-role="content"`
    * Agregar un `id="deviceinfo" al tag `p`
  * Modificar el vinculo de `footer`, ubicar las clases en el vinculo `Device`

```html
      <div data-role="content">
        <div style="text-align:center">
          <h3>Device</h3>
          <p id="deviceinfo">
            Lorem ipsum...
          </p>

        </div>
      </div>
```

Modificar el archivo `www/js/index.js`, agregar en el evento `deviceready` una iteracion sobre la variable provista por el plugin para escribir los datos en el `content` de la pagina `device`
```javascript
onDeviceReady: function() {
  var deviceinfo = $('#deviceinfo');
  $.each(device, function(key, value) {
    deviceinfo.append('<h4>' + key + '</h4');
    deviceinfo.append('<p>' + value + '</p>');
  });
}
```