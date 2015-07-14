Ahora que tenemos gran parte de la aplicacion y los conceptos de compilacion necesitamos preparar nuestro compilador para firmar nuestra aplicacion para poder ser publicada.

El proceso de preparar la aplicacion para publicar, es decir, compilar un *release*, es muy distinto en los casos de **iOS** y **Android**.

## iOS

En **iOS** el proceso es mas simple dado que esta asistido por la *IDE* de Apple, **XCode**. No solo es mas simple, casi no existe otra posibilidad (muy al estilo Apple).

Cuando se quiere empezar el proceso de publicacion, en **XCode**, simplemente debemos generar los **certificados** en el sitio de desarrolladores de Apple y luego apretar un boton en **XCode**: Publicar al AppStore. El resto son tiempos de validacion y completar formularios.

## Android

En **Android** es toda otra historia. Por un lado podriamos usar el **Android Studio**, la par de **XCode** desarrollada por Google para facilitar estas tareas. Pero entender el proceso manual nos va a dar un panorama de que tiene que suceder para que la aplicacion este lista para publicar.

Los pasos manuales en **Android** son:
  * generar una *key* en base a una serie de datos nuestros. Esta *key* no puede ser duplicada **aun ingresando los mismos datos**
  * firmar la aplicacion: significa embeberle la *key* en el archivo binario de la aplicacion compilada
  * alinear la aplicacion compilada y firmada

### Generacion de una *private key*
La *private key* o llave privada es un archivo encriptado que representa la entidad responsable por la aplicacion, como una persona o una empresa. Se genera en base a algoritmos de encriptacion y no puede volver generarse una igual, si se pierde habra que firmar la aplicacion con otra llave.

La llave se guarda en un archivo *keystore*

#### *Keystore*
El archivo *keystore* es un archivo binario que almacena una serie de *keys*, puede estar protegido por una clave y no debe perderse ya que, como mencionamos antes, si se pierde una *key* no puede generarse una igual.

#### *Keytool*
Necesitamos utilizar la aplicacion *keytool*. *keytool* viene con el paquete de Java Runtime Environment (JRE) que instalamos como parte de los requerimientos para poder desarrollar este curso. Es solo cuestion de saber donde encontrarla.

Otro requerimiento fue configurar correctamente la variable de entorno *JAVA_HOME*. Esta representa la ruta a donde se encuentra instsalado JDK/JRE, deberia apuntar a algo como `C:\Program Files\Java\jdk1.8.0_45`. Dentro de este directorio tendremos uno llamado `jre`, dentro de este se encuentra el directorio `bin` y, finalmente, dentro se encuentra `keytool.exe`.

----------

Prueben en una ventana de comando (cmd):
```
dir "%JAVA_HOME%"
```
Deberian ver algo como esto:
```
C:\Users\cg>dir "%JAVA_HOME%"
 Volume in drive C has no label.
 Volume Serial Number is 0CD8-9E9F

 Directory of C:\Program Files\Java\jdk1.8.0_45

18/04/2015  05:54 p.m.    <DIR>          .
18/04/2015  05:54 p.m.    <DIR>          ..
18/04/2015  05:53 p.m.    <DIR>          bin
10/04/2015  11:00 a.m.             3.244 COPYRIGHT
18/04/2015  05:53 p.m.    <DIR>          db
18/04/2015  05:53 p.m.    <DIR>          include
18/04/2015  05:53 p.m.         5.172.313 javafx-src.zip
18/04/2015  05:53 p.m.    <DIR>          jre
18/04/2015  05:53 p.m.    <DIR>          lib
18/04/2015  05:53 p.m.                40 LICENSE
18/04/2015  05:53 p.m.               159 README.html
18/04/2015  05:53 p.m.               527 release
10/04/2015  11:00 a.m.        21.242.025 src.zip
18/04/2015  05:53 p.m.           110.114 THIRDPARTYLICENSEREADME-JAVAFX.txt
18/04/2015  05:53 p.m.           178.403 THIRDPARTYLICENSEREADME.txt
```

----------

Luego, el uso de *keytool* es:

```
keytool -genkey -v -keystore mi.keystore -alias alias_llave -keyalg RSA -keysize 2048 -validity 10000
```
#### Descripcion de parametros
  * -genkey: keytool tiene varias aplicaciones, con este parametro indicamos que queremos generar una *key*
  * -v: verbose
  * -keystore *nombre de archivo.keystore*: usando este parametro podemos indicar el nombre del archivo *keystore* que se generara
  * -alias *nombre de alias*: cada llave almacenada en el *keystore* puede tener un alias, una manera de referirnos a esa llave
  * -keyalg *algoritmo*: el algoritmo que se usara para generar la *key*, en este caso usamos RSA que es lo indicado por las guias de Google
  * -keysize *tamaño*: es el tamaño en bits de la *key*
  * -validity *dias*: cantidad de dias por los cuales sera valida la *key*

En nuestro caso el comando sera algo como:
```
keytool -genkey -v -keystore irec.keystore -alias irec -keyalg RSA -keysize 2048 -validity 10000
```
