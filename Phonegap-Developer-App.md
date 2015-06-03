## Verificar disponibilidad
Para saber si la aplicacion puede correr en nuestro dispositivo, trataremos de instalarla desde el **Google Play Store**.

## Requisitos
La aplicacion de developer de Phonegap requiere ultima version de *phonegap*, y la ultima version de *phonegap* requiere ultima version de *cordova*. Al momento de escribir esto las ultimas versiones estables son:
  * phonegap `5.0.0-0.28.1`
  * cordova `5.0.0`

### Actualizacion de phonegap y cordova
Para actualizar las librerias *phonegap* y *cordova* deberiamos desinstalar primero:
```
npm uninstall -g phonegap cordova
```
Y luego instalar ultimas versiones:
```
npm install -g cordova
npm install -g phonegap
```
Verificamos luego las versiones:
```
C:\Users\cg\Documents\Phonegap\prueba2>phonegap -v
5.0.0-0.28.1

C:\Users\cg\Documents\Phonegap\prueba2>cordova -v
5.0.0
```