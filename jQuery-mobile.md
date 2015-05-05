Asi como anteriormente integramos [Bootstrap](http://getbootstrap.com), ahora incorporaremos [jQuery Mobile](http://jquerymobile.com).

## jQuery Mobile

> jQuery Mobile es un sistema de interfaz basado en HTML5, diseñado para hacer sitios web y aplicaciones que sean *responsive* y accesibles en todos los telefonos, tablets y maquinas de escritorio

## Preparacion

Crear un proyecto nuevo:
```
phonegap create prueba4 --id com.coderhouse.prueba4 --name "00 Prueba 4" -src templates\blank
```

Copiar los directorios `resources/css` y `resources/js` dentro de `www`:
```
xcopy /E /Y resources\css\*.* prueba4\www\css
xcopy /E /Y resources\js\*.* prueba4\www\js
```

En el archivo `www/index.html` reemplazar la referencia a `css/index.css` por `css/jquery.mobile-1.4.5.min.css`:
```html
<!-- <link rel="stylesheet" type="text/css" href="css/index.css" /> -->
<link rel="stylesheet" type="text/css" href="css/jquery.mobile-1.4.5.min.css" />
```

Y agregar llamadas para librerias `jquery` y `jquery.mobile` entre la llamada a `cordova.js` y `js/index.js`:

```
<script type="text/javascript" src="cordova.js"></script>
<script type="text/javascript" src="js/jquery.min.js"></script>
<script type="text/javascript" src="js/jquery.mobile-1.4.5.min.js"></script>
<script type="text/javascript" src="js/index.js"></script>
```