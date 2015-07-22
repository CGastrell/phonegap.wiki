## El *gap* en Phonegap

Asi que... que es el archivo `config.xml` que esta en el raiz del proyecto?

Como vimos cuando estabamos firmando la aplicacion, gran parte de la mecanica del compilador usa archivos `XML`. Los `XML` estan son mas ampliamente aceptados que otros formatos de documentos jerarquizados, y fue la eleccion de la gente de Phonegap para generar un archivo que pudiera reglamentar y configurar una aplicacion ante cualquiera de los compiladores: ant (android), XCode (Mac), VisualStudio (Microsoft)

Dentro tiene un documento XML conformado por configuraciones y opciones para los aspectos basicos de la aplicacion. En su forma mas basica el `config.xml` se ve asi:
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="com.example.hello" version="0.0.1">
  <name>HelloWorld</name>
  <description>
    A sample Apache Cordova application that responds to the deviceready event.
  </description>
  <author email="dev@callback.apache.org" href="http://cordova.io">
    Apache Cordova Team
  </author>
  <content src="index.html" />
  <access origin="*" />
</widget>
```
Define el comportamiento de la aplicacion, el nombre, la version, de donde va a sacar contenido, que permisos necesita, a que URLs podra consultar, etc, etc.

El archivo tiene un `header` de `XML`, obligado para estos formatos, no se cierra, simplemente es parte del standard de `XML`

Luego define un *nodo* (o tag) `widget` y toda la descripcion y configuracion es parte de ese *nodo*, es el *nodo* *top level*. Hagamos una referencia rapida de `XML`:

**Header XML** - Requerido
```xml
<?xml version='1.0' encoding='utf-8'?>
```

**Nodo, propiedades y valores**
```xml
<widget id="com.example.hello" version="0.0.1">
 ^^^^^^ ^^                     ^^^^^^^
    |    |_____propiedades________|
    |
  Nombre de nodo
```

Si miran el `config.xml` de nuestro proyecto se va a ver muy distinto pero no mas complejo. Tiene muchos valores definidos y opciones para la aplicacion, y son todas opciones que Phonegap pone por defecto ahi. Estos son valores y configuraciones que TODAS las app comparten, algo asi como un minimo denominador comun de apps. Vamos a ir viendo por partes los *nodos* y que hacen.

### Basicos
Si vemos la configuracion basica:
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="com.codenautas.interviewrecorder" version="1.0.0" xmlns="http://www.w3.org/ns/widgets" xmlns:gap="http://phonegap.com/ns/1.0">
    <name>Interview Recorder</name>
    <description>
        Hello World sample application that responds to the deviceready event.
    </description>
    <author email="support@phonegap.com" href="http://phonegap.com">
        codenautas
    </author>
    <content src="index.html" />
    <access origin="*" />
</widget>
```

#### Nodos
##### Widget
Nodo *top level* o principal, lleva estas propiedades:
  * `id` - *{String}*: el bendito `id` que les hice poner en todas las aplicaciones que hicimos. Es un FQCN (*Fully Qualified Class Name*) y se define como una propiedad del tag `widget`. Es lo que va a identificar la aplicacion en el dispositivo, sirve para que tanto el dispositivo como el store identifiquen univocamente nuestra aplicacion. Si otra aplicacion apareciera con el mismo `id` significaria que es un update o reemplazo de la primera. Ej: `com.microsoft.internetexplorer`, `ar.gob.gcba.dgeyc`, `com.codenautas.interviewrecorder`
  * `version` - *{SemVer String}*: es un texto, pero con formato de *versionamiento semantico* ([SemVer](http://semver.org/)). Esto es, basicamente, un numero que representa una version especifica de una aplicacion o software. El primer digito es la version *major*, el segundo es el *minor* y el tercero representa el *patch*.
    * *major*: se cambia en ocasiones especiales, generalmente representa un cambio grande. Puede ser de estetica o funcionalidad interna. Pero particularmente en lexico programador es una alerta para cuando dependemos de una aplicacion o libreria: cuando los cambios que se introducen **rompen** compatibilidad es una **obligacion** cambiar el *major version*
    * *minor*: son cambios internos, caracteristicas nuevas, sutiles cambios de interfaz (generalmente porque una nueva *feature* o caracteristica debe ofrecer un elemento nuevo - boton, indicador - necesita este cambio)
    * *patch*: son generalmente fixes, hotfixes y bugfixes. Representan cambios que **nos conviene** adoptar si los hay, dado que es algo que el programador arreglo
  * `xmlns` - *{URL/String}*: indica el *namespace* del `XML`. Dado un *namespace* la aplicacion que lee el `XML` puede buscar el estandar que rige ese `XML` en particular basandose en su *namespace*. Por lo general tambien representa la ubicacion de la documentacion pertinente a ese *namespace*
  * `xmlns:gap` - *{URL/String}*: idem anterior, pero propietario de Phonegap

----------

### :gap:
Hay que aclarar que algunos nodos y propiedades tiene este prefixo/sufijo. No hay realmente documentacion sobre que refiere el prefijo `gap:` o sufijo `:gap`. Solo les puedo contar lo que, a prueba y error, sospecho.

Por lo general no es necesario, cuando aparece es porque el compilador online de Adobe Phonegap, *PhonegapBuild*, lo utiliza para configurar de manera particular algo. No entiendo bien por que, pero cuando compilamos desde nuestra maquina podemos remover estos prefijos/sufijos y la aplicacion va a funcionar igual y, de hecho, si no sacamos algunos no vamos a poder configurar correctamente el nodo o la propiedad.

----------

##### name
Configura un valor *String* que representa el nombre visible de la aplicacion. Es el nombre que aparecera en el store y bajo el icono cuando lo veamos en el dispositivo

##### description
Configura un valor *String* que representa la descripcion de la aplicacion. No recuerdo donde verla en el dispositivo, pero es utilizada por el store para describirla.

##### author
Configura un valor *String* que representa el nombre o identificacion del autor. Puede llevar 2 propiedades
  * `email`- *{Email/String}*: la direccion de correo electronico del autor
  * `href` - *{URL/String}*: el sitio web/dominio del autor

##### content
Es un nodo sin valor, solo configura la propiedad `src` como el archivo que va a usar para el contenido inicial de la aplicacion. Es es, indefectiblemente para aplicaciones de Phonegap, `index.html`

##### access origin
Indica que sitios podra consultar la aplicacion. Por defecto se configura con un asterisco (\*) indicando que puede consultar cualquier sitio de internet.


Ref: [The Config.xml](https://cordova.apache.org/docs/en/4.0.0/config_ref_index.md.html#The%20config.xml%20File)