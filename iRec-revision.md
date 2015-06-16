## Tiempo de viejos amigos: mediaApi

Para agregar la funcionalidad a la interfaz de revision vamos a traer el objeto `mediaApi`, deberia estar en `prueba14`.

Una vez que tengamos copiado `mediaApi` tenemos que hacer varias cosas:
  * ajustar los `id` de los elementos `HTML` para que `mediaApi` encuentre donde estan (`#play`, `#pausa`, `#currentTime`...)
  * inicializar `mediaApi`
  * borrar las respuestas que existen ya que no sabemos exactamente las fechas que tienen
  * aprovechar el `mediaApi.interval` para, ademas de actualizar el tiempo de reproduccion, ir marcando las preguntas por las que ya pasamos
  * sacar los `console.log()` de la funcionalidad de los botones para marcar y para navegar el audio y asignar las llamadas a `mediaApi` para que sean efectivos

### Controles
`mediaApi` busca un boton con `id="play"`, `id="pausa"`, un `<span>` con `id="currentTime"` y un `<span>` con `id="totalTime"`. Tenemos varios de esos elementos, simplemente debemos asignarles los `id` correspondientes.

### Inicializacion
Vamos a inicializar `mediaApi` desde `init()`, pero no vamos a cargar ningun archivo, esto lo haremos desde la consola.