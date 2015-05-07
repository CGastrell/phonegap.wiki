# org.apache.cordova.battery-status

## Preparacion
Crear un proyecto nuevo:
```
phonegap create prueba3 --id com.coderhouse.prueba3 --name "00 Prueba 3" -src templates\blank
```

## Instalacion
Instalar el plugin:
```
cd prueba3
phonegap plugin add ..\templates\org.apache.cordova.battery-status
```

## Uso
A diferencia del plugin *Device*, *Batter Status* no brinda ningun metodo. En lugar de eso, *Battery Status* emite 3 tipos de evento:

  * **batterystatus**: se emite cuando el nivel de la bateria cambia al menos en un 1%, cuando se enchufa y cuando se desenchufa.
  * **batterycritical**: se emite cuando el nivel de bateria alcanza nivel *critico*. Este valor es determinado por el sistema operativo.
  * **batterylow**: se emite cuando el nivel de bateria alcanza nivel *bajo*. Este valor es determinado por el sistema operativo.

La funcion que maneja cualquiera de los 3 eventos recibe un objeto *Event*:
  * `level` {Numero}: entero entre 1 y 100, corresponde al porcentaje de carga de bateria.
  * `isPlugged` {Boolean}: verdadero/falso que indica si el dispositivo esta enchufado.

Nota: el evento recibido tiene todas las propiedades de un evento, solo se especifican las pertinentes a este plugin.

El evento puede ser *escuchado* desde el objeto `window`:

```javascript
window.addEventListener("batterycritical", onBatteryCritical, false);

function onBatteryCritical(event) {
    // Que hacer cuando llegue a nivel critico
    alert("Nivel de bateria critico " + event.level + "%\nBuscar enchufe!");
}

window.addEventListener("batterystatus", onBatteryStatus, false);

function onBatteryStatus(event) {
    // Manejar el evento
    alert("Carga: " + event.level + "; Enchufado: " + event.isPlugged);
}
```

## Prueba

Editar el archivo `www/js/index.js` y agregar a `app` los metodos:
```javascript
var app = {
    //...
    //...,
    onBatteryStatus: function(evt) {
        // Manejar el evento
        alert("Carga: " + evt.level + "%; Enchufado: " + evt.isPlugged);
    },
    onBatteryCritical: function(evt) {
        // Que hacer cuando llegue a nivel critico
        alert("Nivel de bateria critico " + evt.level + "%\nBuscar enchufe!");
    }
```

Y en la funcion que maneja el evento `deviceready`, agregar:
```javascript
onDeviceReady: function() {
  app.receivedEvent('deviceready');
  window.addEventListener('batterystatus', app.onBatteryStatus, false);
  window.addEventListener('batterycritical', app.onBatteryCritical, false);
},
```

Correr la aplicacion y verificar el funcionamiento:
```
phonegap run android
```

## Html
Modificar el archivo `www/index.html`, eliminar la llamada a `www/css/index.css` y agregar estilos:
```html
<!-- <link rel="stylesheet" type="text/css" href="css/index.css" /> -->
<style>
    @viewport{height:device-height}
    @viewport{width:device-width}
    html, body {
        margin:0;
        padding:0;
        height: 100%;
        position: relative;
        background-color: #DDD;
    }
    #container {
        height: 0%;
        width: 100%;
        position: absolute;
        bottom: 0;
        background-color: green;
    }
    h1 {text-align: center;}
</style>
```

Agregar `id` al `div` principal:
```html
...
<div class="app" id="container">
...
```

Modificar la funcion que maneja el evento `batterystatus` para que se vea asi:
```javascript
onBatteryStatus: function(evt) {
    // Manejar el evento
    document.getElementById('container').style.height=evt.level + "%";
    document.getElementsByTagName('h1')[0].innerHTML=evt.level + "%";
    var p = document.querySelector('.received');
    var status = evt.isPlugged ? "Enchufado" : "Desenchufado";
    p.innerHTML = p.innerHTML + "<br />" + status;
}
```

Volver a correr la aplicacion, probar desenchufando y volviendo a enchufar el dispositivo.