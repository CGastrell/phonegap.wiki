Repasando un poco los modulos anteriores:

### Phonegap CLI

```
phonegap create nombre-del-dir --id id.de.aplicacion --name "Nombre de aplicacion" -src template
```

### Instalacion de plugin

**Local**
```
phonegap plugin add ruta\al\plugin
```

**Remoto**
```
phonegap plugin add repositorio
```

### Incorporar estilos y librerias
Al igual que con cualquier pagina web:
```
│───.cordova
│───hooks
│───platforms
│───plugins
└───www
    ├───css <---- Estilos CSS
    ├───img <---- Imagenes
    ├───js  <---- Librerias
    └───index.html <---- Pantalla principal
```