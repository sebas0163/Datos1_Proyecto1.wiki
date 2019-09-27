A continuación se presentará una breve descripción de los algoritmos más importantes en la implementación del editor de circuitos.

## Establecimiento de conexiones
Este algoritmo una serie de funciones que permite la conexión y su función principal se divide en dos: la conexión interruptor-compuerta y conexión compuerta-compuerta. Para poder ejecutar la conexión interruptor-compuerta, se debe identificar cual interruptor de la lista de interruptores se está seleccionando y hacia que compuerta se desea establecer la conexión. Esto se desarrolla mediante los eventos del mouse, en donde se toma la el interruptor cuando se hace clic en él, toma la posición de donde se libera y verifica a que compuerta pertenece es posición para así tomarla y tenerla de referencia para los pasos posteriores.

Una vez finalizada esta parte todos los datos se guardan en la linea creada. A la hora de probar el circuito, se recorre la lista que contiene las lineas, por cada linea se toman los datos del interruptor y de la compuerta, estos son enviados a una función que va a tomar a la compuerta y le va a asociar a una de sus entradas el valor del interruptor. También en esta parte entra en juego el patrón de diseño, pero esto se explicará más adelante.

Para el segundo tipo de conexión el funcionamiento es muy similar, con la diferencia de que el objeto del que se tomara la salida es una compuerta y se buscará en otro tipo de lista, la cual sería la lista de compuertas, pero fuera de eso todo el funcionamiento es igual.

## Calculo del Circuito
