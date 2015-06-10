## Duracion

Ni bien se instancia el archivo de audio, las variables `_position` y _`duration` permanecen sin inicializar. Por lo cual, en nuestra inicializacion, no podemos configurar el `<span>` que habiamos ubicado para ese uso.

### Resumen
Despues de varias pruebas encontre que para obtener la duracion 2 cosas tienen que suceder:
  * El archivo debe empezar a reproducirse
  * Al menos una llamada a `getCurrentPosition` debe ejecutarse

