Cuando se crea un proyecto de Phonegap puede verse esta estructura:
```
│───.cordova
│───hooks
│───platforms
│───plugins
└───www
    ├───css
    ├───img
    ├───js
    └───index.html
```

Basicamente los directorios tienen este uso:

* `platforms`: almacena un directorio por cada plataforma para la cual se compilara la aplicacion (android, ios, wp8, etc). 
* `plugins`: almacena los plugins que se van instalando
* `www`: contiene la aplicacion. Es la estructura basica de una aplicacion web: /css, /js, /img e index.html

Los archivos a editar se encuentran en la carpeta `www`. Cualquier cambio que se haga sobre estos archivos se veran reflejados en la aplicacion.