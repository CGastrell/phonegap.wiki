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

El archivo `index.html` deberia verse asi:

```html
<!DOCTYPE html>
<!--
  Copyright (c) 2012-2014 Adobe Systems Incorporated. All rights reserved.

  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ASF licenses this file
  to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
   KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
-->
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="format-detection" content="telephone=no" />
    <meta name="msapplication-tap-highlight" content="no" />
    <!-- WARNING: for iOS 7, remove the width=device-width and height=device-height attributes. See https://issues.apache.org/jira/browse/CB-4323 -->
    <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width, height=device-height, target-densitydpi=device-dpi" />
    <link rel="stylesheet" type="text/css" href="css/bootstrap.min.css" />
    <link rel="stylesheet" type="text/css" href="css/bootstrap-theme.min.css" />
    <title>Bootstrap Hello World</title>
  </head>
  <body style="padding-top:70px">

    <nav class="navbar navbar-inverse navbar-fixed-top">
      <div class="container">
        <div class="navbar-header">
          <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
            <span class="sr-only">Toggle navigation</span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
          </button>
          <a class="navbar-brand" href="#">Bootstrap theme</a>
        </div>
        <div id="navbar" class="navbar-collapse collapse">
          <ul class="nav navbar-nav">
            <li class="active"><a href="#">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
            <li class="dropdown">
              <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-expanded="false">Dropdown <span class="caret"></span></a>
              <ul class="dropdown-menu" role="menu">
                <li><a href="#">Action</a></li>
                <li><a href="#">Another action</a></li>
                <li><a href="#">Something else here</a></li>
                <li class="divider"></li>
                <li class="dropdown-header">Nav header</li>
                <li><a href="#">Separated link</a></li>
                <li><a href="#">One more separated link</a></li>
              </ul>
            </li>
          </ul>
        </div><!--/.nav-collapse -->
      </div>
    </nav>

    <div class="container theme-showcase" role="main">

      <!-- Main jumbotron for a primary marketing message or call to action -->
      <div class="jumbotron">
        <h1>Theme example</h1>
        <p>Hello Bootstrap</p>
      </div>


      <div class="page-header">
        <h1>Buttons</h1>
      </div>
      <p>
        <button type="button" class="btn btn-lg btn-default">Default</button>
        <button type="button" class="btn btn-lg btn-primary">Primary</button>
        <button type="button" class="btn btn-lg btn-success">Success</button>
        <button type="button" class="btn btn-lg btn-info">Info</button>
        <button type="button" class="btn btn-lg btn-warning">Warning</button>
        <button type="button" class="btn btn-lg btn-danger">Danger</button>
        <button type="button" class="btn btn-lg btn-link">Link</button>
      </p>
      <p>
        <button type="button" class="btn btn-block btn-default">Default</button>
        <button type="button" class="btn btn-block btn-primary">Primary</button>
        <button type="button" class="btn btn-block btn-success">Success</button>
        <button type="button" class="btn btn-block btn-info">Info</button>
        <button type="button" class="btn btn-block btn-warning">Warning</button>
        <button type="button" class="btn btn-block btn-danger">Danger</button>
        <button type="button" class="btn btn-block btn-link">Link</button>
      </p>

    </div>



    <div class="app">
      <h1>PhoneGap</h1>
      <div id="deviceready" class="blink">
        <p class="event listening">Connecting to Device</p>
        <p class="event received">Device is Ready</p>
      </div>
    </div>
    <script type="text/javascript" src="cordova.js"></script>
    <script type="text/javascript" src="js/jquery.min.js"></script>
    <script type="text/javascript" src="js/bootstrap.min.js"></script>
    <script type="text/javascript" src="js/fastclick.js"></script>
    <script type="text/javascript" src="js/index.js"></script>
    <script type="text/javascript">
      app.initialize();
      if ('addEventListener' in document) {
          document.addEventListener('DOMContentLoaded', function() {
              FastClick.attach(document.body);
          }, false);
      }
    </script>
  </body>
</html>
```