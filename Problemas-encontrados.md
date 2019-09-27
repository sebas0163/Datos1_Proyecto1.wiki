# Problemas Solucionados
### Modificar el método y la clase lineas.
A la hora de crear la clase lineas y sus métodos para dibujarlas, esta se implementó con el graphics context del canvas en el que se estaba trabajando. Es importante recalcar que esto si funcionaba, pero a la hora de tratarla como un objeto no se podía ya que la linea era un dibujo y no un objeto.

Para solucionar el problema se optó en crear instancias de la clase linea de JavaFx, lo cual permitía que estas fueran tratadas como objetos y poder tomar sus atributos al hacer clic. Otra medida derivada de este problema fue eliminar el canvas, debido a que era utilizado únicamente para dibujar las lineas y al cambiar la forma de hacerlo, esto pasó a ser obsoleto.

### Actualizar entradas
El problema encontrado en este caso es que a la hora de cambiar un valor a una entrada, las salidas del circuito no se modificaban lo cual hacia que el cálculo fuera erróneo. La solución a este problema fue hacer uso del patrón Observer, donde por cada cambio en una entrada se envía una notificación a todas las compuertas dependientes.

### Solucionar el operar Inmediato
A la hora de hacer una conexión  