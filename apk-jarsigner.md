Ahora que tenemos nuestra *key* en un *keystore* habra que firmar la aplicacion. Para esto vamos a necesitar usar la aplicacion *jarsigner* que tambien se encuentra en el paquete JDK/JRE.

Para esto vamos a hacer otro archivo *.bat* con el mismo contenido que *keytool.bat* y vamos a cambiarlo para que llame a la aplicacion `jarsigner`:
```
"%JAVA_HOME%"\bin\jarsigner %*
```

Si lo modificaron correctamente y lo ejecutan sin parametros deberian ver un detalle de como se usa y cuales son los parametros.

Para firmar necesitamos saber donde se encuentra el archivo .apk

