Referencias:

  * https://github.com/apache/cordova-plugin-file
  * http://docs.phonegap.com/en/edge/cordova_file_file.md.html
  * http://www.raymondcamden.com/2014/11/05/Cordova-Example-Writing-to-a-file
  * http://stackoverflow.com/questions/16245767/creating-a-blob-from-a-base64-string-in-javascript
  * http://www.html5rocks.com/en/tutorials/file/filesystem/

## File Plugin

Este plugin implementa una File API basada, entre otras, en las especificaciones de [HTML5 File API](http://www.w3.org/TR/FileAPI/). Tambien implementa una interfaz de [FileWriter](http://dev.w3.org/2009/dap/file-system/file-writer.html).

**En breve**: permite leer y escribir archivos al dispositivo

**No tan breve**: por las medidas de seguridad y las especificaciones mencionadas, es uno de los plugins mas complejos de implementar.

### File API: uso basico
La File API tiene un esquema asincronico de funcionamiento. Esto es, ninguno (o casi ninguno) de sus metodos nos devolvera un archivo o puntero, todo sera a traves de *callbacks*.

La File API cuenta con objetos para referenciar cada uno de los items que concierne al sistema de archivos. Cada objeto tendra metodos para acceder a sus descendientes a traves de llamadas asincronicas. Es esta metodologia la que hace complejo implementar un lector/escritor de archivos.

Los objetos mas relevantes son:
  * FileSystem
  * DirectoryEntry
  * FileEntry
  * File
  * FileReader
  * FileWriter

Jerarquicamente, esto se ve asi:
```javascript
window.requestFileSystemURL(LocalFileSystem.PERSISTENT, 0, onFileSystemSuccess, onFail);

function onFileSystemSuccess(fileSystem) {
  //obtenemos el fileSystem
  fileSystem.getDirectory('./files', function(directoryEntry) {
    //obtenemos el directorio
    directoryEntry.getFile('test.txt', function(fileEntry) {
      //obtenemos el archivo
      fileEntry.file(function(fileObject) {
        //una vez que tenemos el archivo en un objeto
        var reader = new FileReader();
        reader.onloadend = function() {
          //mostramos el contenido (si es texto)
          console.log(this.result);
        }
        reader.readAsText(fileObject);
      });
    });
  });
}

function onFail(error) {
  console.log(error)
}
```

### Constantes
El File Plugin provee una serie de metodos y constantes. Las constantes son referencias a distintos esquemas de sistemas de archivos.

* `cordova.file.applicationDirectory`
* `cordova.file.applicationStorageDirectory`
* `cordova.file.dataDirectory`
* `cordova.file.cacheDirectory`
* `cordova.file.externalApplicationStorageDirectory`
* `cordova.file.externalDataDirectory`
* `cordova.file.externalCacheDirectory`
* `cordova.file.externalRootDirectory`
* `cordova.file.tempDirectory`
* `cordova.file.syncedDataDirectory`
* `cordova.file.documentsDirectory`

Estas constantes existen para cubrir las posibilidades segun el sistema de archivos de la plataforma. Estas constantes corresponden, segun la plataforma, a estas rutas del sistema de archivos:

### iOS
| Device Path                                    | `cordova.file.*`            | `iosExtraFileSystems` | r/w? | persistent? | OS clears | sync | private |
|:-----------------------------------------------|:----------------------------|:----------------------|:----:|:-----------:|:---------:|:----:|:-------:|
| `/var/mobile/Applications/<UUID>/`             | applicationStorageDirectory | -                     | r    |     N/A     |     N/A   | N/A  |   Yes   |
| &nbsp;&nbsp;&nbsp;`appname.app/`               | applicationDirectory        | bundle                | r    |     N/A     |     N/A   | N/A  |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`www/`     | -                           | -                     | r    |     N/A     |     N/A   | N/A  |   Yes   |
| &nbsp;&nbsp;&nbsp;`Documents/`                 | documentsDirectory          | documents             | r/w  |     Yes     |     No    | Yes  |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NoCloud/` | -                           | documents-nosync      | r/w  |     Yes     |     No    | No   |   Yes   |
| &nbsp;&nbsp;&nbsp;`Library`                    | -                           | library               | r/w  |     Yes     |     No    | Yes? |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NoCloud/` | dataDirectory               | library-nosync        | r/w  |     Yes     |     No    | No   |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Cloud/`   | syncedDataDirectory         | -                     | r/w  |     Yes     |     No    | Yes  |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Caches/`  | cacheDirectory              | cache                 | r/w  |     Yes*    |  Yes\*\*\*| No   |   Yes   |
| &nbsp;&nbsp;&nbsp;`tmp/`                       | tempDirectory               | -                     | r/w  |     No\*\*  |  Yes\*\*\*| No   |   Yes   |

### Android:
| Device Path                                     | `cordova.file.*`            | `AndroidExtraFileSystems` | r/w? | persistent? | OS clears | private |
|:------------------------------------------------|:----------------------------|:--------------------------|:----:|:-----------:|:---------:|:-------:|
| `file:///android_asset/`                        | applicationDirectory        |                           | r    |     N/A     |     N/A   |   Yes   |
| `/data/data/<app-id>/`                          | applicationStorageDirectory | -                         | r/w  |     N/A     |     N/A   |   Yes   |
| &nbsp;&nbsp;&nbsp;`cache`                       | cacheDirectory              | cache                     | r/w  |     Yes     |     Yes\* |   Yes   |
| &nbsp;&nbsp;&nbsp;`files`                       | dataDirectory               | files                     | r/w  |     Yes     |     No    |   Yes   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Documents` |                             | documents                 | r/w  |     Yes     |     No    |   Yes   |
| `<sdcard>/`                                     | externalRootDirectory       | sdcard                    | r/w  |     Yes     |     No    |   No    |
| &nbsp;&nbsp;&nbsp;`Android/data/<app-id>/`      | externalApplicationStorageDirectory | -                 | r/w  |     Yes     |     No    |   No    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cache`     | externalCacheDirectry       | cache-external            | r/w  |     Yes     |     No\*\*|   No    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`files`     | externalDataDirectory       | files-external            | r/w  |     Yes     |     No    |   No    |

### Codigos de error
Cuando exista un error, se ejecutara la funcion que hayamos provisto como *Error Handler* y esta recibira alguno de estos codigos:

| Cod. | Constante                     |
|-----:|:------------------------------|
|    1 | `NOT_FOUND_ERR`               |
|    2 | `SECURITY_ERR`                |
|    3 | `ABORT_ERR`                   |
|    4 | `NOT_READABLE_ERR`            |
|    5 | `ENCODING_ERR`                |
|    6 | `NO_MODIFICATION_ALLOWED_ERR` |
|    7 | `INVALID_STATE_ERR`           |
|    8 | `SYNTAX_ERR`                  |
|    9 | `INVALID_MODIFICATION_ERR`    |
|   10 | `QUOTA_EXCEEDED_ERR`          |
|   11 | `TYPE_MISMATCH_ERR`           |
|   12 | `PATH_EXISTS_ERR`             |
