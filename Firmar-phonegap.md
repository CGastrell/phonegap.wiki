Para firmar una aplicacion automaticamente solo corriendo
```
phonegap build android --release
```
debemos completar datos necesarios para que `ant` pueda encontrarlos, a saber:
  * donde se encuentra nuestro *keystore*
  * que alias queremos utilizar de ese *keystore*
  * donde encontrar los passwords tanto del *keystore* como de la *key* (referenciada por su alias dentro del *keystore*

Estos pasos pueden ser mas o menos engorrosos que la firma manual del *.apk*, pero una vez que los tengamos hechos no necesitaremos volver a hacerlos a menos que removamos la plataforma (android) o cambiemos algo en el *key/keystore*.

## Archivos
Lo primero que tenemos que saber es que archivos vamos a usar y como se relacionan entre si.

Vamos a referirnos a estos archivos por la ruta **relativa** al directorio del proyecto, es decir, el directorio que tiene los directorios `www`, `platforms`, `plugins`, `hooks` y `.cordova`:
```
+---irec
    +---.cordova
    +---hooks
    +---platforms
    +---plugins
    \---www
```

### Keystore
El archivo *keystore*, que a esta altura deberia llamarse `irec.keystore`, ya saben que es y que tiene dentro. Estara (o deberia estar) en el directorio *raiz* del proyecto, es decir, a la misma altura que el directorio `www`:
```
+---irec
    |   config.xml
    |   icon.png
    |   irec.keystore  <--- archivo keystore
    |   jarsigner.bat
    |   keytool.bat
    |   secure.properties
    |   zipalign.bat
    +---.cordova
    +---hooks
    +---platforms
    +---plugins
    \---www
```
### build.xml
El archivo `build.xml` tiene una serie de instrucciones para el compilador. Dentro de `build.xml` necesitamos verificar que el compilador este buscando 2 archivos: `ant.properties` y `custom_rules.xml`. El archivo `build.xml` se encuentra en `platforms/android/build.xml`:
```
+---irec
    +---.cordova
    +---hooks
    +---platforms
    |   \---android
    |       |   ant.properties
    |       |   custom_rules.xml
    |       \   build.xml <-- archivo
    +---plugins
    \---www
```

### ant.properties
El archivo `ant.properties` guarda la ubicacion del archivo `irec.keystore` y el *alias* que queremos usar para que el compilador (*ant*) pueda encontrarlo.

Este archivo no suele estar creado de antemano, hay que crearlo. Podemos cambiar su ubicacion, pero por defecto `ant` lo buscara en el directorio `platforms/android`:
```
+---irec
    +---.cordova
    +---hooks
    +---platforms
    |   \---android
    |       |   ant.properties <-- archivo
    |       |   custom_rules.xml
    |       \   build.xml
    +---plugins
    \---www
```

### secure.properties
Crearemos este archivo a la par de `irec.keystore`, inicialmente vacio. Este archivo tendra nuestro password para el *keystore* y el *alias* que lleva dentro (*key*). **No tiene que estar incluido en el repositorio** a menos que el repositorio sea privado:
```
+---irec
    |   config.xml
    |   icon.png
    |   irec.keystore
    |   jarsigner.bat
    |   keytool.bat
    |   secure.properties  <--- este archivo
    |   zipalign.bat
    +---.cordova
    +---hooks
    +---platforms
    +---plugins
    \---www
```