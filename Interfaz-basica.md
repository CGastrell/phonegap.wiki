## Reproduccion

Para desarrollar la interfaz vamos a empezar con una estructura basica de `HTML`. Teoricamente este `HTML` deberia cubrir las necesidades de la interfaz de reproduccion:
```html
<div>
  <button>Grabar</button>
  <button>Pausa</button>
  <button>Play</button>
  <button>Rew 10'</button>
  <span>07:41</span>
</div>
<input type="checkbox" disabled name="check1" value="1" /> Preséntese y cuénteme por qué quiere hacer el curso de Phonegap
<button>Go!</button>
<br />
<input type="checkbox" disabled name="check2" value="2" /> Nombre
<button>Go!</button>
<button>Go!</button>
<br />
<input type="checkbox" disabled name="check3" value="3" /> Edad
<button>Go!</button>
<br />
<input type="checkbox" disabled name="check4" value="4" /> Conocimientos previos
<br />
<input type="checkbox" disabled name="check5" value="5" /> Experiencia en mobile
<br />
<input type="checkbox" disabled name="check6" value="6" /> Experiencia general
<br />
```
Varias cosas podrian estar mejor:
  * si esta es una vista de *revision*, los *checkbox* nos podrian complicar la vida. Solo necesitamos **ver** la lista. Nuestra interaccion con la lista sera para saltar directamente a una respuesta o para saber en que punto estamos. Si removemos los checkbox la lista se hace mas simple.
  * vamos a querer, eventualmente, poder interactuar con la lista de respuestas, asi que deberiamos encerrarlas en otro `<p>` que podamos identificar
  * cada una de las *respuestas* va a ocupar una linea, entonces tambien podemos encerrarlas en un `<div>` y remover los `<br />`

```html
<div>
  <button>Grabar</button>
  <button>Pausa</button>
  <button>Play</button>
  <button>Rew 10'</button>
  <span>07:41</span>
</div>
<div id="respuestas">
  <div>
    Preséntese y cuénteme por qué quiere hacer el curso de Phonegap
  </div>
  <div>
    Nombre
  </div>
  <div>
    Edad
  </div>
  <div>
    Conocimientos previos
  </div>
  <div>
    Experiencia en mobile
  </div>
  <div>
    Experiencia general
  </div>
</div>
```

Vamos a tomar este `HTML` y lo vamos a probar en un proyecto nuevo. El proyecto lo vamos a probar con *jQuery Mobile*:
```
phonegap create irec --id com.codenautas.interviewrecorder --name "00 Prueba iRec" -src templates\jqm
```
Editamos el archivo `www/index.html` y vamos a pegar el `HTML` dentro del `<div data-role="content">` (reemplacen todo el contenido).

Por el momento no necesitamos correr esto en el dispositivo. Abramos el archivo `www/index.html` en el browser y veamos como se ve. Spoiler alert: horrible.

Lo primero que vemos es que los botones se ubican usando un *bloque*, nosotros necesitamos que esten uno al lado del otro (inline). Veamos documentacion de *jQuery Mobile* para ver como ubicar botones *inline*: http://demos.jquerymobile.com/1.4.5/button-markup/

Corregimos el `HTML` y deberia quedarnos algo asi:
```html
<div>
  <button class="ui-btn ui-btn-inline ui-mini">Grabar</button>
  <button class="ui-btn ui-btn-inline ui-mini">Pausa</button>
  <button class="ui-btn ui-btn-inline ui-mini">Play</button>
  <button class="ui-btn ui-btn-inline ui-mini">Rew 10"</button>
  <button class="ui-btn ui-btn-inline ui-mini ui-btn-b">07:41</button>
  <span>07:41</span>
</div>
<div id="respuestas">
  <div>
    Preséntese y cuénteme por qué quiere hacer el curso de Phonegap
  </div>
  <div>
    Nombre
  </div>
  <div>
    Edad
  </div>
  <div>
    Conocimientos previos
  </div>
  <div>
    Experiencia en mobile
  </div>
  <div>
    Experiencia general
  </div>
</div>
```