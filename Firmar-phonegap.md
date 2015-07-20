Para firmar una aplicacion automaticamente solo corriendo
```
phonegap build android --release
```
debemos completar datos para que `ant` encuentre los datos necesarios, a saber:
  * donde se encuentra nuestro *keystore*
  * que alias queremos utilizar de ese *keystore*
  * donde encontrar los passwords tanto del *keystore* como de la *key* (referenciada por su alias dentro del *keystore*

Estos pasos pueden ser mas o menos engorrosos que la firma manual del *.apk*, pero una vez que los tengamos hechos no necesitaremos volver a hacerlos a menos que removamos la plataforma (android) o cambiemos algo en el *key/keystore*.

## Archivos
Para saber especificamente cuales archivos vamos a editar y crear los voy a escribir con la ruta completa **relativa** al directorio del proyecto, es decir, el directorio que tiene los directorios `www`, `platforms`, `plugins`, `hooks` y `.cordova`:
```
+---irec
    +---.cordova
    +---hooks
    +---platforms
    +---plugins
    \---www
```

### Keystore
El archivo *keystore*, que a esta altura deberia llamarse `irec.keystore`, estara en el directorio *raiz* del proyecto, es decir, a la misma altura que el directorio `www`:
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

### secure.properties
Crearemos este archivo a la par de `irec.keystore`, inicialmente vacio:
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