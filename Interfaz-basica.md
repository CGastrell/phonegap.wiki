## Reproduccion

Para desarrollar la interfaz vamos a empezar con una estructura basica de `HTML`. Teoricamente este `HTML` deberia cubrir las necesidades de la interfaz de reproduccion:
```html
<p>
  <button>Grabar</button>
  <button>Pausa</button>
  <button>Play</button>
  <button>Rew 10'</button>
  <span>07:41</span>
</p>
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
Por otro lado, si esta es una vista de *revision*, los *checkbox* nos podrian complicar la vida. Solo necesitamos **ver** la lista. Nuestra interaccion con la lista sera para saltar directamente a una respuesta o para saber en que punto estamos. Si removemos los checkbox la lista se hace mas simple:
```html
<p>
  <button>Grabar</button>
  <button>Pausa</button>
  <button>Play</button>
  <button>Rew 10'</button>
  <span>07:41</span>
</p>
Preséntese y cuénteme por qué quiere hacer el curso de Phonegap
<br />
Nombre
<br />
Edad
<br />
Conocimientos previos
<br />
Experiencia en mobile
<br />
Experiencia general
<br />
```
Ver en browser


----------------
REVIEW!

Asi que vamos a tomar este `HTML` y lo vamos a pegar en un proyecto nuevo. El proyecto lo vamos a probar con *jQuery Mobile*:
```
phonegap create irec --id com.codenautas.interviewrecorder --name "00 Prueba iRec" -src templates\jqm
```
Editamos el archivo `www/index.html` y vamos a pegar el `HTML` dentro del `<div data-role="content">` (reemplacen todo el contenido).

Por el momento no necesitamos correr esto en el dispositivo. Abramos el archivo `www/index.html` en el browser y veamos como se ve. Spoiler alert: horrible.

Hicimos algo mal? Seguro, pero la estructura deberia estar bien. Veamos como se ve sin *jQuery Mobile*. Editen el archivo `www/index.html` y busquen esta linea:
```html
<link rel="stylesheet" type="text/css" href="css/jquery.mobile-1.4.5.min.css" />
```
Editen la linea para insertar un error en el path del *CSS* (de manera tal que no lo encuentre), por ejemplo anteponiendo un caracter al path: `css/jquery.mobile-1.4.5.min.css` -> `1css/jquery.mobile-1.4.5.min.css`. Graben y actualicen la pagina del browser.

Mejor? Para que las cosas se vean como queremos con *jQuery Mobile* tenemos que saber como se usan. Veamos la pagina de demos de *jQuery Mobile*: 