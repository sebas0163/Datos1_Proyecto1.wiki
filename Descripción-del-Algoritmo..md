A continuación se presentará una breve descripción de los algoritmos más importantes en la implementación del editor de circuitos.

## Establecimiento de Conexiones
Este algoritmo una serie de funciones que permite la conexión y su función principal se divide en dos: la conexión interruptor-compuerta y conexión compuerta-compuerta. Para poder ejecutar la conexión interruptor-compuerta, se debe identificar cual interruptor de la lista de interruptores se está seleccionando y hacia que compuerta se desea establecer la conexión. Esto se desarrolla mediante los eventos del mouse, en donde se toma la el interruptor cuando se hace clic en él, toma la posición de donde se libera y verifica a que compuerta pertenece es posición para así tomarla y tenerla de referencia para los pasos posteriores.

Una vez finalizada esta parte todos los datos se guardan en la linea creada. A la hora de probar el circuito, se recorre la lista que contiene las lineas, por cada linea se toman los datos del interruptor y de la compuerta, estos son enviados a una función que va a tomar a la compuerta y le va a asociar a una de sus entradas el valor del interruptor. También en esta parte entra en juego el patrón de diseño, pero esto se explicará más adelante.

Para el segundo tipo de conexión el funcionamiento es muy similar, con la diferencia de que el objeto del que se tomara la salida es una compuerta y se buscará en otro tipo de lista, la cual sería la lista de compuertas, pero fuera de eso todo el funcionamiento es igual.

## Cálculo del Circuito
Para la ejecución de este algoritmo se parte del hecho de que las listas se encuentran ordenadas y alineadas. Entonces se tiene que parte en primera instancia del la lista de lineas que posee los datos de las conexiones interruptor-compuerta, en donde asigna a las entradas de la compuerta con el valor del interruptor (como ya se había mencionado anteriormente). Posterior a esto, en cuanto una compuerta tiene todas sus entradas asignadas pasa a operar y calcular sus salidas según su tabla de verdad. Esto ocurre con todas las compuertas, por lo que es muy importante que todas las compuertas cuenten con sus entradas asignadas para poder ejecutar el cálculo.

## Patrón de Diseño Observer
A la hora de realizar una conexión de cualquier tipo y también a la hora de hacer el cálculo de las salidas del circuito, este patrón entra en juego. El funcionamiento de este algoritmo se implementa para cada compuerta y cada interruptor.

En el momento de establecer una conexión, la compuerta que tomará de referencia una salida se guardará en una lista de observadores, y la entrada de dicha compuerta que es dependiente de la salida, se guardará en otra lista. Si un interruptor o una compuerta tiene un cambio en su salida, notificará a los observadores. Por cada observador actualizará su entrada dependiente y lo hará calcular su salida nuevamente. 

## Cálculo de la tabla de verdad
Este se puede considerar como un algoritmo complejo o que está compuesta por muchas funciones, situación similar a la que se mencionó con el primer algoritmos explicado.

Para comenzar con el cálculo se crea una lista cuya largo es la cantidad de entradas asociadas a un interruptor. En esa lista inicialmente todos sus elementos son true. Esta lista se va a ir modificando según el número de iteraciones, pero esto se retomará más adelante.

Posterior a esta parte, de la lista se tomarán las compuerta que están asociadas a un interruptor, para así poder trabajar únicamente con ellas, ya que las demás no son necesaria para este proceso. Una vez que se tiene las compuertas correspondientes estás son añadidas a una lista y son enviadas a la función que realiza el cálculo de las tabla.

Para realizar el cálculo de la tabla se debe de realizar 2^n iteraciones, en donde n es el numero de entradas. En esta función entra en uso la lista de compuertas y la lista de valores. Por cada iteración se verifica si hay que hacer algún cambio en la lista de valores, ya que de esta se tomarán los datos que se le asignará en cada ciclo a la entrada correspondiente, es decir que el valor en la posición 0 de la lista de valores es el que tomará la entrada que está en la posición 0 de la lista de compuertas.

Retomando la idea de la actualización de la lista de valores, se definen condiciones para que esta cambie. Por ejemplo para el valor de la posición 0, cambia cuando el numero de iteraciones es igual a la raíz de 2^n.

Volviendo al calculo de la tabla por cada entrada se le asignará un valor específico de la lista de valores y también simultáneamente se crea una nueva lista que va agregando los valores de las entradas, todo esto mediante un ciclo que se cumple cuando las entradas ya han sido asignadas. En cuanto el ciclo es terminado se opera de nuevo el circuito con las nuevas entradas y la  nueva lista se envía a una nueva función que añade a esa lista las salidas del circuito.

Terminado este proceso la nueva lista se añade a otra lista denominada tabla de verdad, formando una matriz. La matriz es guardada una vez que se cumplen las iteraciones y también es enviada para que sea mostrada en interfaz.

## Encapsular el Circuito
Para encapsular el circuito, antes se debe de calcular la tabla de verdad, ya que sin esto, el circuito no tiene sentido. 
Una vez que la función de guardar comienza, se crea una nueva instancia de la clase "nuevaCompuerta" en la cual se le asigna la tabla de verdad, el número de entradas y el número de salidas, estos datos tomados de la instancia "ejecutar".

Una vez realizado este paso la función se encarga de limpiar la zona de ejecución, reiniciar la instancia de ejecución y añade la nueva compuerta a la paleta de compuertas.

* Nota: la instancia de ejecución es la que contiene todos los datos necesarios para la creación del nuevo circuito.