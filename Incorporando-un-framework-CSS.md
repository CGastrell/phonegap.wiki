Para ayudarnos a crear una aplicacion para moviles incorporaremos un framework CSS

## Que es un framework CSS?

Los frameworks CSS son una serie de reglas y utilidades de base para cualquier aplicacion web. Estan construidos con distintas estrategias pero el fin es el mismo: sin duplicar codigo que el HTML se vea bien (o lo mejor posible) en cualquier tamaño. 

Surgieron ante la necesidad de poder mostrar el mismo HTML en pantallas de distintos tamaños. Utilizan *media queries* para determinar las dimensiones y configurar reglas CSS segun las propiedades de la pantalla, generando asi estilos *responsive* que pueden adaptarse.

## Ejemplos

http://getbootstrap.com/

### Mobile

http://demos.jquerymobile.com/1.4.5/intro/

Ratchet

Framework7

OnsenUI

Ionic

Material Design

## Prueba

Crear un proyecto nuevo de Phonegap
```
phonegap create prueba2 --id com.coderhouse.prueba2 --name "00 Prueba 2" -src templates\bootstrap
```
Esta vez creamos el proyecto en base a uno llamado `bootstrap`.

Si editamos el archivo `www/index.html` vemos los cambios en la estructura. Para que el framework funcione correctamente necesitamos incluir:

* archivos CSS
* archivos Javascript

En el archivo HTML ya estan incluidas las llamadas a los CSS en la seccion de `HEAD`:
```html
    <link rel="stylesheet" type="text/css" href="css/bootstrap.min.css" />
    <link rel="stylesheet" type="text/css" href="css/bootstrap-theme.min.css" />
```

Y casi al final del documento, la inclusion de los archivos javascript necesarios. En este caso, jQuery y bootstrap:
```html
    <script type="text/javascript" src="js/jquery.min.js"></script>
    <script type="text/javascript" src="js/bootstrap.min.js"></script>
    <script type="text/javascript" src="js/fastclick.js"></script>
    <script type="text/javascript" src="js/index.js"></script>
```
**Nota**: el orden es importante. *Bootstrap* necesita *jQuery* para funcionar correctamente, por ende lo incluimos luego de incluir jQuery.

**FastClick**: libreria para eliminar 300ms de delay que tienen los dispositivos moviles.

Dejamos incluido el archivo `index.js` el cual inicializa la aplicacion.