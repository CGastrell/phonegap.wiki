# org.apache.cordova.camera

El plugin `camera` nos dara acceso a la camara de fotos del dispositivo. Esto sera posible gracias a una API que nos permita llamar funciones de la camara para luego capturar el resultado (foto, error, opciones).

## Event Handler vs Callback

Ya vimos como manejar eventos (`addEventListener` y `jQuery.on`) y como se utiliza una funcion (Event Handler) para interactuar con el evento especificado. Otro concepto muy similar es el de *callback*.

Un **callback** es una funcion que *atiende* la respuesta de un comando. Es decir, ejecutamos el comando, pero este no nos devuelve un valor, este comando espera que nosotros le digamos que hacer con el resultado. Este resultado debe estar especificado en la documentacion del comando.

Este tipo de funcionalidad es implicita en las APIs que ejecutan llamadas entre dos interfaces/plataformas o bien cuando se trata de una llamada remota. La ventaja de usar un *callback* radica en no tener que frenar el codigo de la aplicacion que lo implementa, similar al manejo de eventos.

En este caso en particular, utilizando la camara del dispositivo, al comando que accederemos sera `getPicture` y veremos que los parametros que debemos utilizar son, en lugar de valores comunes, funciones para manejar la respuesta de la camara (foto, error, cancel).

## Instalacion
Para probar el plugin crearemos un proyecto basado en jQuery Mobile:
```
phonegap create prueba10 --id com.coderhouse.prueba10 --name "00 Prueba 10" -src templates\jqm
```
Recuerdan como instalar un plugin? Este se encuentra en `templates\org.apache.cordova.camera`:
```
cd prueba10
phonegap plugin add ..\templates\org.apache.cordova.camera
```
## Descripcion
