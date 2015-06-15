## Reproduccion

Para desarrollar la interfaz vamos a empezar con una estructura basica de `HTML`. Teoricamente este `HTML` deberia cubrir las necesidades de la interfaz de reproduccion:
```html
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
Asi que vamos a tomar este `HTML` y lo vamos a pegar en un proyecto nuevo. El proyecto lo vamos a probar con *jQuery Mobile*:
```
phonegap create irec --id com.codenautas.interviewrecorder --name "00 Prueba iRec" -src templates\jqm
```
