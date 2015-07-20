Para firmar una aplicacion automaticamente solo corriendo
```
phonegap build android --release
```
debemos completar datos para que `ant` encuentre los datos necesarios, a saber:
  * donde se encuentra nuestro *keystore*
  * que alias queremos utilizar de ese *keystore*
  * donde encontrar los passwords tanto del *keystore* como de la *key* (referenciada por su alias dentro del *keystore*

