## Modelo propuesto para una revision de entrevista

El modelo de una entrevista mencionado en el caso de uso 4 tiene esta estructura:
```javascript
{
  interview: 34,
  start: '2001-12-14T21:59:43.10-03:00',
  stop: '2001-12-14T22:11:02.35-03:00',
  tags: [
    {
      ref: 1,
      time: '2001-12-14T22:00:18.15-03:00'
    },
    {
      ref: 5,
      time: '2001-12-14T22:03:21.33-03:00'
    },
    {
      ref: 2,
      time: '2001-12-14T22:04:02.22-03:00'
    },
    {
      ref: 3,
      time: '2001-12-14T22:04:02.43-03:00'
    },
    {
      ref: 5,
      time: '2001-12-14T22:07:41.56-03:00'
    }
  ]
}
```
Es decir, este es el resultado de una entrevista. Tiene una referencia *interview* que suponemos va a ser una simple manera de identificarla entre otras. Tiene un `Date` de inicio y otro de fin. Por ultimo tiene un `array` de *tags* que guardan referencia a la pregunta contestada y un `Date` para calcular en que momento de la grabacion fue contestada.

Podemos inferir entonces que el modelo de la entrevista es algo asi:
```javascript
{
  nombre: 'Curso Phonegap',
  preguntas: {
    1: "Preséntese y cuénteme por qué quiere hacer el curso de Phonegap",
    2: "Nombre",
    3: "Edad",
    4: "Conocimientos previos",
    5: "Experiencia en mobile",
    6: "Experiencia general"
  }
}
```
Con este modelo tentativo ya podemos generarlo e iterar para generar la lista de nuestra interfaz.

Vamos a generar una funcion en el archivo `www/js/index.js` que nos devuelva esta estructura:
```javascript
function crearEntrevista() {
  var entrevista = {
    nombre: 'Curso Phonegap',
    preguntas: {
      1: "Preséntese y cuénteme por qué quiere hacer el curso de Phonegap",
      2: "Nombre",
      3: "Edad",
      4: "Conocimientos previos",
      5: "Experiencia en mobile",
      6: "Experiencia general"
    }
  };
  return entrevista;
}
```

