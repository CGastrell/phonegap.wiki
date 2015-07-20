Ahora que tenemos nuestra *key* en un *keystore* habra que firmar la aplicacion. Para esto vamos a necesitar usar la aplicacion *jarsigner* que tambien se encuentra en el paquete JDK/JRE.

Para esto vamos a hacer otro archivo *.bat* con el mismo contenido que *keytool.bat* y vamos a cambiarlo para que llame a la aplicacion `jarsigner`:
```
"%JAVA_HOME%"\bin\jarsigner %*
```

Si lo modificaron correctamente y lo ejecutan sin parametros deberian ver un detalle de como se usa y cuales son los parametros.

## Parametros para `jarsigner`
Segun [documentacion de Android](http://developer.android.com/tools/publishing/app-signing.html#signing-manually), `jarsigner` deberia correrse de esta manera:
```
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore my_application.apk alias_name
```
  * -verbose
  * -sigalg SHA1withRSA: algoritmo de la firma
  * -digestalg SHA1: nombre del algoritmo para crear una representacion unica
  * -keystore [ARCHIVO]: ubicacion del archivo *keystore*
  * [archivo.apk]: ubicacion del archivo *.apk*
  * [alias]: el alias de la firma **dentro del keystore** que pretendemos usar

Asi que, si estamos en el directorio `irec` (donde se encuentra el directorio `www`, `platforms`) y nombramos nuestro *keystore* `irec.keystore` podemos ejecutar:
```
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore irec.keystore platforms\android\ant-build\CordovaApp-release-unsigned.apk irec
```
Cuando termine, podemos corroborar la firma ejecutando:
```
jarsigner -verify -verbose -certs platforms\android\ant-build\CordovaApp-release-unsigned.apk
```
El resultado sera una validacion archivo por archivo dentro de la aplicacion y finalmente deberia decir `jar verified`

Por ultimo resta [alinear el contenido del archivo](apk-zipalign) para optimizar el uso de memoria de la aplicacion