# Problemas Solucionados
### Modificar el método y la clase lineas.
A la hora de crear la clase lineas y sus métodos para dibujarlas, esta se implementó con el graphics context del canvas en el que se estaba trabajando. Es importante recalcar que esto si funcionaba, pero a la hora de tratarla como un objeto no se podía ya que la linea era un dibujo y no un objeto.

Para solucionar el problema se optó en crear instancias de la clase linea de JavaFx, lo cual permitía que estas fueran tratadas como objetos y poder tomar sus atributos al hacer clic. Otra medida derivada de este problema fue eliminar el canvas, debido a que era utilizado únicamente para dibujar las lineas y al cambiar la forma de hacerlo, esto pasó a ser obsoleto.

### Actualizar entradas
El problema encontrado en este caso es que a la hora de cambiar un valor a una entrada, las salidas del circuito no se modificaban lo cual hacia que el cálculo fuera erróneo. La solución a este problema fue hacer uso del patrón Observer, donde por cada cambio en una entrada se envía una notificación a todas las compuertas dependientes.

### Solucionar el operar Inmediato
A la hora de asociar una linea a una compuerta esta lanzaba un error, debido a que tomaba la salida de la compuerta asociada en el momento, la cual no existía ya que el no había operado aún. La solución fue crear un método probar que asigne las conexiones hasta que se le indique.

### Error al hacer una conexión después de eliminar una compuerta
Cuando se eliminaba una compuerta, si se quería hacer una nueva conexión con una nueva compuerta, esto resultaba imposible y que el programa no lo permitía. La solución fue crear un indice que se reiniciara cuando la compuerta era borrada, así todas las compuertas dependientes a esta, pudieran volver a conectarse con otras.

### Modificar el método operar de las compuertas XOR y NXOR
Error al calcular la tabla de verdad de cada compuerta.

# Problemas no solucionados

### Error al borrar una compuerta después de probar el circuito
Posterior de que se realiza una prueba es imposible borrar una compuerta del circuito, si es posible eliminar todas, pero una sola, resulta imposible.