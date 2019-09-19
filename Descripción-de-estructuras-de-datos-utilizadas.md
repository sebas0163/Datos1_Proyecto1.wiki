# Listas Simplemente Enlazadas

En su totalidad, el proyecto, fue realizado con listas simplemente enlazadas. Estas, al ser genéricas, permitieron almacenar gran diversidad de datos que fueron útiles para el funcionamiento de la aplicación.

Para comenzar, la lista está compuesta por nodos que contienen dos posiciones de memoria, la primera guarda el dato que se agregó a la lista y la otra se encarga en apuntar al siguiente nodo o a null. Una de las funciones principales de esta estructura de datos es el almacenar las compuertas que se van utilizando para la creación de un nuevo circuito. Todas las compuerta añadidas se les asigna un numero de posición que no cambia a no ser de que se elimine una compuerta de la misma (posterior se retomará este punto).

La lista implementada posee varios métodos que permite interactuar de manera fluida con los datos, entre ellos tenemos:

* Añadir un elemento a la lista: permite crear un nodo que contenga el valor que se desea agregar a al lista y enlazarlo al ya existente.
* Obtener la posición: permite obtener la posición de la lista en la que se ubica el objeto.
* Buscar: permite retornar un nodo que se encuentra en una posición especifica de la lista.
* Verificar: como lo dice su nombre, verifica si existe un elemento en la lista.
* Eliminar: permite borrar un nodo en una posición dada.
* Modificar: este método permite modificar el valor de una posición de la lista.

Las listas también fueron usadas para almacenar los valores de las entradas y salidas de cada compuerta, así también se facilitaba la modificación de estas. Un caso muy relevante para la implementación  de las listas fue tomarlas para la instauración del patrón de diseño observer en la cual se guardan los observadores de una compuerta o un interruptor.

La implentación de las lista es también usada para guardar datos relacionados a la interfaz, elementos tales como lineas, labels, círculos, entre otros.

Con respecto a la visualización de las conexiones de cada compuerta mediante esta estructura, se puede decir que las posiciones de todas las listas sus posiciones son simultaneas, esto quiere decir que conforme se agregaba una compuerta n en la lista de compuertas, en la lista de lineas y la de labels se está agregando en la misma posición los elementos relacionados a esta compuerta. Esto puede quedar más claro con el siguiente diagrama:

![](https://github.com/sebas0163/Datos1_Proyecto1/blob/master/src/Interfaz/Imagenes/diagrama%20listas.png)
