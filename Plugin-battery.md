# org.apache.cordova.battery-status

## Preparacion
Crear un proyecto nuevo:
```
phonegap create prueba3 --id com.coderhouse.prueba3 --name "00 Prueba 3" -src templates\blank
```

## Instalacion
Instalar el plugin:
```
cd prueba3
phonegap plugin add ..\templates\org.apache.cordova.battery-status
```

## Uso
A diferencia del plugin *Device*, *Batter Status* no brinda ningun metodo. En lugar de eso, *Battery Status* emite 3 tipos de evento:

  * batterystatus: se emite cuando el nivel de la bateria cambia al menos en un 1%, cuando se enchufa y cuando se desenchufa.
  * batterycritical: se emite cuando el nivel de bateria alcanza nivel *critico*. Este valor es determinado por el sistema operativo.
  * batterylow: se emite cuando el nivel de bateria alcanza nivel *bajo*. Este valor es determinado por el sistema operativo.

La funcion que maneja cualquiera de los 3 eventos recibe un objeto con 2 propiedades:
  * `level` {Numero}: entero entre 1 y 100, corresponde al porcentaje de carga de bateria.
  * `isPlugged' {Boolean}: verdadero/falso que indica si el dispositivo esta enchufado.

El evento puede ser *escuchado* desde el objeto `window`:

```javascript
window.addEventListener("batterycritical", onBatteryCritical, false);

function onBatteryCritical(info) {
    // Que hacer cuando llegue a nivel critico
    alert("Nivel de bateria critico " + info.level + "%\nBuscar enchufe!");
}

window.addEventListener("batterystatus", onBatteryStatus, false);

function onBatteryStatus(info) {
    // Manejar el evento
    console.log("Carga: " + info.level + "; Enchufado: " + info.isPlugged);
}
```
