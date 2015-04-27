Crear un proyecto basico `primerprueba`

```
phonegap create primerprueba
```

Dentro del mismo veremos esta estructura de directorios:
```
│───.cordova
│───cordova
│───hooks
│───platforms
│───plugins
└───www
    ├───css
    ├───img
    ├───js
    └───index.html
```

Editar, sin borrar nada, el archivo `www/index.html` con algo visible de manera tal que podamos visualizar los cambios cuando corramos el proyecto. Estos cambios deberian poder previsualizarse abriendo `www/index.html` en Chrome.

## Create

El comando para crear un proyecto puede ser mas especifico. `phonegap create` puede llevar estos parametros:

```
phonegap create <path> <id> <name>
```

  * `path` es la carpeta que se creara para el proyecto
  * `id` es un identificador de la aplicacion con forma de FQCN (o reverse DNS). Si no se provee, se usara `com.phonegap.hello-world` por defecto. Ej: `ar.gob.gcba.prueba1`
  * `name` es el nombre de la aplicacion. Por defecto las aplicaciones de phonegap se llaman "Hello World". Ej: *Encuestas GCBA*

El comando `create` tambien puede llamarse especificando cada parametro por separado:
```
phonegap create encuestas --name "Encuestas GCBA" --id ar.gob.gcba.encuestas1

// o en su forma abreviada:

phonegap create encuestas -i ar.gobgcba.encuestas1 -n "Encuestas GCBA"
```

Si bien al momento de desarrollar y probar pueda parecer inutil configurar estos parametros, sera importante al momento de publicacion de una aplicacion. En las tiendas de aplicaciones, tanto el **id** como la **version** son corroborados antes de poder hacer una aplicacion o incluso llegar a publicarla.

