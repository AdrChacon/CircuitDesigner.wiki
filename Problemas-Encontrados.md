**Problema**: Intentar guardar un circuito en una compuerta ocasiona que el programa deje de responder...  
Descripción: Luego de crear un circuito, al hacer click en el botón para guardarlo en una compuerta personalizada hace que el programa deje de responder, la única opción en este momento es cerrarlo.  
Progreso: Se intentó cambiar la forma en que se guardan las compuertas, no hay cambio, el programa sigue congelándose cuando se intenta guardar un circuito en una compuerta.

***

>**Problema**: Intentar eliminar una compuerta conectada de la interfaz gráfica causa error (NullPointer)  
Descripción: Si se añaden 2 compuertas al circuito y se intenta eliminar la primera que se agregó, ocurre un error, sin embargo si se intentan eliminar en orden, es posible eliminar ambas.  
Solución: El método que maneja la eliminación del una compuerta de sus observadores tenía un error, el el primer bucle for debía eliminar referencias a sí mismo en la lista de inputs de cada elemento de la lista de sus outputs, pero intentaba eliminarse a sí mismo en la lista de outputs de cada elemento de la lista de sus outputs...

***

>**Problema**: Complicaciones al intentar mover una compuerta en la interfaz gráfica  
Descripción: Al añadir una compuerta al área de trabajo e intentar moverla, la compuerta parpadea de un lugar a otro mientras se mueve.
Progreso: Se cambió la forma en que se actualiza la posición de la compuerta y la imagen dejó de parpadeas, sin embargo ahora cuando se intenta mover, la imagen se posiciona en un lugar incorrecto.  
Solución: La forma en que se actualizaba la posición de la imagen era incorrecta.

***


>**Problema**: Intentar añadir una nodo a la lista que representa el circuito por medio de la interfaz causa error.  
Descripción del problema: Cuando se crea una compuerta, se supone que se añada inmediatamente a la lista que representa el circuito actual, sin embargo cuando se intenta hacer esto, ocurre una excepción (NullPointerException).  
Solución: La lista que representa el circuito nunca se inicializaba


***

> **Problema**: Algoritmo que verifica los estados de las compuertas no funciona como se espera.  
Descripción del problema: El algoritmo tiene un error lógico, al utilizar distintos tipos de bucles (una función llama a otra que utiliza un bucle For en la cual esta llama a otra función que utiliza un bucle While) el programa se atasca en un bucle infinito.  
Solución: Utilizando la herramienta de depuración de Eclipse, se pudo encontrar que el algoritmo sí se atascaba en un bucle, el problema resultó ser que al final del bucle While, cuando se debía cambiar el nodo actual, solo se hacía la llamada al nodo, pero no se cambiaba el nodo actual en sí.  

***

> **Problema**: El primer nodo de las listas enlazadas nuevas siempre es nulo  
Descripción del problema: Error lógico, al llamar la función de añadir un nuevo nodo a una lista enlazada vacía, sin embargo si se crea la lista enlazada ya conteniendo un primer nodo, es posible añadir más nodos a esta.  
Solución: La función de añadir un nuevo nodo a la lista enlazada validaba cuando la lista estaba vacía de manera incorrecta, ocasionando que nunca se definiera el nuevo nodo como el primer nodo de la lista.  
