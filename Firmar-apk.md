Ahora que tenemos gran parte de la aplicacion y los conceptos de compilacion necesitamos preparar nuestro compilador para firmar nuestra aplicacion para poder ser publicada.

## Firmar una app (APK)

Para validar las aplicaciones en el store la aplicacion debe certificar que es nuestra. En el caso de las aplicaciones de Android esto puede hacerse directamente desde la computadora donde estamos trabajando. La firma estara basada en una serie de datos provistos dentro de una llave o *key*.

Para firmar la aplicacion necesitaremos generar un *key* y para esto necesitamos utilizar la aplicacion *keytool*. La aplicacion *keytool* viene instalada con el paquete de Java Runtime Environment (JRE) que instalamos como parte de los requerimientos para poder desarrollar este curso. Es solo cuestion de saber donde encontrarla.

Otro requerimiento fue configurar correctamente la variable de entorno *JAVA_HOME*, la cual deberia apuntar a algo como `C:\Program Files\Java\jdk1.8.0_45`. Dentro de este directorio tendremos uno llamado `jre`, dentro de este se encuentra el directorio `bin` y, finalmente, dentro se encuentra `keytool.exe`.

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

### Generar una *private key*
La *private key* o llave privada es un archivo encriptado que representa la entidad responsable por la aplicacion, como una persona o una empresa. Se genera en base a algoritmos de encriptacion y no puede volver generarse una igual, si se pierde habra que firmar la aplicacion con otra llave.

La llave se guarda de un *keystore* (key-store, va bien?)

### *Keystore*
El archivo *keystore* es un archivo binario que almacena una serie de *keys*, puede estar protegido por una clave y no debe perderse ya que, como mencionamos antes, si se pierde una *key* no puede generarse una igual.

