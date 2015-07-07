Usando un poco la aplicacion encontre estos problemas:
  * si entro a una revision y, sin darle play, apreto un boton `Go!`, se marcan los botones correctamente pero al darle play empieza desde el principio.
    * de misma manera, habiendo clickeado en `play` y luego `pausa`, si estoy en pausa y hago click en un boton de `Go!` el reloj no se actualiza
  * si en medio de una entrevista hago click en el boton para ir para atras no tengo idea que sucede, pero la entrevista no se guarda (y asumo que se arma un despelote porque la aplicacion sigue grabando)
  * (sabido) si en medio de una revision hago click en el boton para atras tambien se arma despelote
  * (sabido) si agrego un tag en una revision luego puedo volver a esa revision y veo el tag marcado como un boton `Go!`, pero si salgo de la aplicacion y vuelvo a entrar perdi ese tag
  * (sabido) el boton de stop en la revision no hace nada
  * (sabido) el boton de volver 10 segundos no funciona
  * no se ve pero como lo programamos nosotros cada vez que empezamos una entrevista se crea el archivo de audio y si volvemos para atras y no tomamos esa entrevista la entrevista no se graba (bien) pero el archivo de audio queda creado y es basura que tenemos que limpiar


Esta lista conforma una serie de *issues* que vamos a ir resolviendo.
  * [intervenir el boton de volver en la vista de revision](iRec-revision-backbutton)
  * [intervenir el boton de volver en la vista de entrevista](iRec-entrevista-backbutton)
  * [corregir funcionalidad de los botones `Go!` para que funcionen correctamente si el archivo de revision no esta reproduciendose](iRec-seekbuttons)
  * [guardar los cambios en una entrevista hechos durante una revision](iRec-guardar-cambios-entrevista)
  * [dar funcionalidad al boton para volver 10 segundos](iRec-backTen-button)
  * [dar funcionalidad al boton stop en la revision](iRec-revision-stop-button)
  * [buscar archivos en el directorio audio y comparar con los archivos de las entrevistas](iRec-orphans)