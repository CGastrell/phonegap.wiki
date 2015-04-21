# Instalacion

Si bien no es una dependencia, se recomienda tener instalado [Git](http://git-scm.com/) 

## NodeJS

Para un entorno configurado se necesita [NodeJS](https://nodejs.org/download/). Luego se podra instalar **Phonegap** desde una ventana de comando usando [npm](http://npmjs.com):

```
npm install -g phonegap
```
http://phonegap.com/install/

Tambien instalaremos Plugman y Cordova, para tener de soporte
```
npm install -g plugman cordova
```

**Nota**: el parametro `-g` en `npm` implica una instalacion global, accesible desde cualquier ubicacion del sistema de archivos.

Ante cualquier error en la instalacion, deberan revisarse los errores y corregir para luego intentar una nueva instalacion.

## Oracle JDK/JRE

Descargar e instalar Java Developmet Kit:

http://www.oracle.com/technetwork/java/javase/downloads/index.html
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## ANT
Apache ANT es un *asistente* para builds principalmente en Java. Descargar y descomprimir en el mismo directorio donde se instalo el JDK

![ubicacion de carpeta ANT](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-picture1.png)

## Android SDK

Instalar el administrador de SDK de Android:

http://developer.android.com/sdk/installing/index.html

**Nota**: no es necesario descargar el Android Studio, con solo descargar el SDK *standalone* es suficiente.

Luego de instalar y correr, descargamos los paquetes de soporte, incluyendo el Google USB driver:

![Google USB driver](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-picture.png)

## Paths

Debemos configurar ciertas variables de entorno, para eso hay que hacer click con el boton derecho del mouse en *Mi PC* o *Equipo* y seleccionar *Propiedades* del menu que se desplega. Una vez ahi, buscar **Configuraciones avanzadas** y dentro de este el boton de acceso a **Variables de entorno**. Ahi habra que configurar estas variables:

![ANT HOME](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-pictur1e-300x129.png)

![JAVA HOME](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-pict2ure-300x129.png)

![ANT HOME BIN](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-pictu3re-300x131.png)

![SDK Path](http://cdn.bealers.com/wp-content/uploads/2014/06/Untitled-pic4ture-300x126.png)

## Emulador

Para correr las aplicaciones sin tener que utilizar un dispositivo real podemos crear un *Virtual Device*.

Ubicar la carpeta de instalacion del Android SDK, ejecutar *ADB Manager* y crear un dispositivo estandar.

## Prueba
Una vez concretados todos los pasos, abrir una ventana de comando y ejecutar:
```
phonegap create prueba
```
Este comando deberia crear una aplicacion basica en una carpeta **test**. Para probar que todo este funcionando, ingresar a la carpeta y emular la aplicacion corriendo.

```
cd prueba
phonegap emulate android
```