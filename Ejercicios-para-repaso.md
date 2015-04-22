Breve practica

Dado el siguiente codigo Javascript

```javascript
function Vehiculo() {
  if(!(this instanceof Vehiculo)){
    return new Vehiculo();
  }
  this.ruedas = 4;
  this.puertas = 4;
  this.color = "negro";
}
Vehiculo.prototype.getColor = function() {
  return this.color;
}

function Coupe(color) {
  Vehiculo.call(this);
  this.color = color || this.color;
  this.puertas = 2;
  return this;
}
//heredar antes de cualquier aplicacion de polimorfismo!
Coupe.prototype = Object.create(Vehiculo.prototype);

//polimorfismo
Coupe.prototype.getColor = function() {
  var color = this.color;
  if(color[color.length - 1] === "o") {
    color = color.substring(0, color.length - 1) + "a";
  }
  return "Coupe " + color;
}
```

1. Extender la clase `Vehiculo` siguiendo el patron de `Coupe` para generar una subclase `Camion` que tenga las propiedades:
  1. `puertas` igual a 2
  1. `ruedas` igual a 10
1. Agregar metodo `getRuedas` a la clase `Camion`, que devuelva la cantidad de ruedas del camion.
1. Agregar metodo `setRuedas` a la clase `Camion` para poder redefinir la cantidad de ruedas.
1. Extender la clase `Coupe` con subclase `CoupeDeportiva`, con propiedad `velocidad` por defecto en 180.
1. Agregar metodos `setVelocidad` y `getVelocidad` a la subclase `CoupeDeportiva` para redefinir y obtener el valor de `velocidad`.
1. Instanciar al menos 1 vez cada clase en variables:
  1. `micamion`
  1. `micoupe`

De manera tal que al ejecutar este codigo el mismo no devuelva errores y coincida con los resultados esperados:
```javascript
var micamion = new Camion();

console.log(micamion.getRuedas()); //deberia imprimir 10

micamion.setRuedas(18);
console.log(micamion.getRuedas()); //deberia imprimir 18

var micoupe = new CoupeDeportiva();

console.log(micoupe.getVelocidad()); //deberia imprimir 180

micoupe.setVelocidad(230);
console.log(micoupe.getVelocidad()); //deberia imprimir 230
```

Recomiendo usar un archivo html simple, incluirle el codigo Javascript en un tag `<script>`. Visualizando el archivo en Chrome podemos hacer uso de la consola para monitorear los mensajes.
