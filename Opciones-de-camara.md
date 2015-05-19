## Estilo CSS

Las fotos que saquemos con el proyecto anterior probablemente se vean enormes y no entren en la pantalla del dispositivo. Para corregir esto agregaremos un estilo CSS en el `<head>` de la pagina.

Editar el archivo `www/index.html` y agregar justo antes de cerrar `</head>`:
```html
    <style>
      .galeria img {
        border: 1px solid #999;
        max-width: 100%;
      }
    </style>
```
Esto hara que las imagenes (`<img>`) dentro de un elemento que tenga la clase `.galeria` no pueda ser mas ancho que el 100% del elemento.

Volver a correr la aplicacion para probar este comportamiento.

## Opciones
Combinando las distintas opciones de la camara podemos:

### Obtener fotos de la galeria
Para obtener fotos de la galeria hay que llamar a `getPicture` proporcionando la opcion `sourceType: Camera.PictureSourceType.PHOTOLIBRARY`.

Editamos nuevamente el archivo `www/index.html` y agregamos un segundo boton:
```html
      <div data-role="footer" data-position="fixed">
        <a href="#" id="sacarfoto" class="ui-btn ui-icon-camera ui-btn-icon-left">Sacar foto</a>
<!-- agregar este boton -->
        <a href="#" id="elegirfoto" class="ui-btn ui-icon-grid ui-btn-icon-left">Importar foto</a>
      </div>
```
Y luego editaremos `www/js/index.js`. Necesitamos 2 modificaciones:
  * Agregar un metodo que ejecute `getPicture` con la opcion necesaria
  * Agregar un `successCallback` que, a diferencia del anterior, recibira la URI del archivo de foto.

```javascript
  buscarFoto: function(){
    var opciones = {
      sourceType: Camera.PictureSourceType.PHOTOLIBRARY
    }
    navigator.camera.getPicture(camara.onFileUriSuccess, camara.onError, opciones);
  },
  onFileUriSuccess: function(imageData) {
    $('.galeria img').first().attr('src',imageData);
  },
```

### Guardar fotos en el dispositivo
Editar el archivo `www/js/index.js`, agregar un nuevo metodo con las opciones:
```javascript
  guardarFoto: function(){
    var opciones = {
      destinationType: Camera.DestinationType.NATIVE_URI,
      saveToPhotoAlbum: true
    }
    navigator.camera.getPicture(camara.onFileUriSuccess, camara.onError, opciones);
  },
```