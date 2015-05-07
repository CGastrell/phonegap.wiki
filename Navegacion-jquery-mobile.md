## Paginas en jQuery Mobile

En el `body` de un HTML jQuery Mobile permite tener varias paginas. Esto responde basicamente a la necesidad de minimizar el impacto de la descarga de recursos.

A su vez, la navegacion es efectuada a traves de llamadas internas, logrando un efecto de inmediatez en las transiciones.

En el ultimo ejercicio incorporamos jQuery Mobile a una aplicacion de Phonegap. Para agregar mas paginas solo debemos insertar mas elementos (`div`) con el atributo `data-role="page"`:

```
  <div data-role="page" id="home">
    <div data-role="header">
      <h1>Encabezado</h1>
    </div>
    <div data-role="content">
      Contenido
    </div>
    <div data-role="footer">
      Pie
    </div>
  </div>

  <div data-role="page" id="otra">
    <div data-role="header">
      <h1>Otro encabezado</h1>
    </div>
    <div data-role="content">
      Mas contenido
    </div>
    <div data-role="footer">
      Otro Pie
    </div>
  </div>
```

Si bien esto significa un mejor rendimiento, la navegacion entre paginas tambien es particular. Dado el ejemplo anterior, para navegar las paginas debemos agregar vinculos del estilo:
```
<a href="#otra">Otra pagina</a>
<a href="#home">Pagina principal</a>
```

Continuando con el ejemplo anterior:

```
  <div data-role="page" id="home">
    <div data-role="header">
      <h1>Encabezado</h1>
    </div>
    <div data-role="content">
      Contenido
      <br />
      <a href="#otra">Pagina siguiente</a>
    </div>
    <div data-role="footer">
      Pie
    </div>
  </div>

  <div data-role="page" id="otra">
    <div data-role="header">
      <h1>Otro encabezado</h1>
    </div>
    <div data-role="content">
      Mas contenido
      <br />
      <a href="#home">Volver a la pagina inicial</a>
    </div>
    <div data-role="footer">
      Otro Pie
    </div>
  </div>
```