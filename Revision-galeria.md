> Si anda, esta bien

## Una de las maneras de hacerlo...

El `index.html`...
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="format-detection" content="telephone=no" />
    <meta name="msapplication-tap-highlight" content="no" />
    <!-- WARNING: for iOS 7, remove the width=device-width and height=device-height attributes. See https://issues.apache.org/jira/browse/CB-4323 -->
    <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width, height=device-height, target-densitydpi=device-dpi" />
    <link rel="stylesheet" type="text/css" href="css/jquery.mobile-1.4.5.min.css" />
    <script type="text/javascript" src="js/jquery.min.js"></script>
    <title>Galeria</title>
    <style>
      .picThumb {
        width: 20%;
        float: left;
        background-size: cover;
        background-position: center center;
        overflow: hidden;
      }
      img.foto {
        max-width: 100%;
      }
    </style>
  </head>
  <body>

    <div data-role="page" id="home">
      <div data-role="header">
        <h1>Galeria de fotos</h1>
      </div>
      <div data-role="content" class="galeria">

      </div>
      <div data-role="footer" data-position="fixed">
        <a href="#" id="sacarFoto" style="display:block" class="ui-btn ui-btn-b ui-icon-camera ui-btn-icon-top">Foto!</a>
      </div>
    </div>

    <div data-role="page" id="fotoView">
      <div data-role="header">
        <a href="#" class="ui-btn" data-rel="back">Volver</a>
        <h1>Foto</h1>
      </div>
      <div data-role="content">
        <img class="foto" src="" />
      </div>
    </div>
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript" src="js/index.js"></script>
    <script type="text/javascript" src="js/jquery.mobile-1.4.5.min.js"></script>
    <script type="text/javascript">
      app.initialize();
      $(document).on("ready", function() {
        console.log('setting jqm');
        // configuracion de jQuery Mobile para phonegap
        $.mobile.allowCrossDomainPages = true;
        $.support.cors = true;
        $.mobile.buttonMarkup.hoverDelay = 0;
        $.mobile.pushStateEnabled = false;
        $.mobile.defaultPageTransition = "none";
      });
    </script>
  </body>
</html>
```
El `index.js`...
```javascript
var camara = {
  initialize: function() {
    if(localStorage.galeria) {
      $.each(JSON.parse(localStorage.galeria), function(i,e){
        camara.addPictureToGallery(e);
      });
    }else{
      localStorage.galeria = JSON.stringify([]);
    }
    $('#sacarFoto').on('click', camara.sacarFoto);
  },
  sacarFoto: function() {
    var options = {
      destinationType : Camera.DestinationType.DATA_URL,
      sourceType : Camera.PictureSourceType.CAMERA,
      saveToPhotoAlbum: true
    };

    navigator.camera.getPicture(camara.onDataUrlSuccess, camara.onError, options);
  },
  addPictureToGallery: function(image) {
    var pic = $('<div />')
      .addClass('picThumb')
      .appendTo('.galeria');

    pic.click(function(e){
      $('#fotoView img').first().attr('src',image);
      $('body').pagecontainer('change','#fotoView')
    });
    var thumbWidth = pic.innerWidth();
    pic.innerHeight(thumbWidth);
    pic.css('background-image', 'url('+image+')');
  },
  onFileUriSuccess: function(imageUri) {
    console.log(imageData);
    camara.addPictureToGallery(imageUri);

    //traigo la galeria del localStorage, agrego
    //la nueva imagen y vuelvo a almacenar
    var fotos = JSON.parse(localStorage.galeria);
    fotos.push(imageUri);
    localStorage.galeria = JSON.stringify(fotos);
  },
  onDataUrlSuccess: function(imageData) {
    // console.log(imageData);
    camara.addPictureToGallery('data:image/jpeg;base64,' + imageData);

    //traigo la galeria del localStorage, agrego
    //la nueva imagen y vuelvo a almacenar
    var fotos = JSON.parse(localStorage.galeria);
    fotos.push('data:image/jpeg;base64,' + imageData);
    localStorage.galeria = JSON.stringify(fotos);

  },
  onError: function(message){
    console.log(arguments);
    alert('Error: ' + message);
  }
};
var app = {
  // Application Constructor
  initialize: function() {
    this.bindEvents();
  },
  // Bind Event Listeners
  //
  // Bind any events that are required on startup. Common events are:
  // 'load', 'deviceready', 'offline', and 'online'.
  bindEvents: function() {
    document.addEventListener('deviceready', this.onDeviceReady, false);
  },
  // deviceready Event Handler
  //
  // The scope of 'this' is the event. In order to call the 'receivedEvent'
  // function, we must explicitly call 'app.receivedEvent(...);'
  onDeviceReady: function() {
    camara.initialize();
  }
};
```

## Lo importante
El plugin Camera permite tomar fotos, de la galeria o de la camara, y nos devuelve un **URI** o un archivo codificado en **base64**. Podemos utilizar el archivo y almacenarlo, podemos referenciar al **URI** (los que hayan podido, digan como).

Esta es una implementacion poco eficiente, lo mejor sera guardar los archivos para luego accederlos: [File Plugin](Plugin-File)