Ver documentacion

Buscar el plugin. Ubicar los repositorios de Apache y sus replicas en Github. 

https://github.com/apache/cordova-plugin-vibration


# Instalacion

```
phonegap plugin add ..\templates\org.apache.cordova.vibration
```

# A vibrar

Editar el `www/index.html`. Necesitamos identificar facilmente un boton para asignarle funcionalidad.

```html
        <button id="boton1" type="button" class="btn btn-block btn-default">Default</button>
```

Editar el archivo `www/js/index.js`:
```javascript
//...
    onDeviceReady: function() {
        app.receivedEvent('deviceready');

        //completar y fixear
        
    },
//...
```
