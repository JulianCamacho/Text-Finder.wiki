### Quicksort

* Este es un algoritmo de ordenamiento que funciona de la siguiente manera: 
Primero se elije un elemento central de la lista que se quiere ordenar, el cual se denomina pivote. Mediante dos indices (uno al inicio y otro al final de la lista) se recorre la lista, cuando un elemento es menor que el pivote se hace swap y se coloca a la izquierda del pivote, cuando un elemento es mayor que este se hace swap y se coloca a la derecha del pivote. Al final de esta iteración,  el pivote está en el lugar que le corresponde. 
Luego se separa la lista en dos, tomando como punto de quiebre el pivote, y a cada una de estas listas se les aplica el algoritmo recursivamente.

### BubbleSort 

* Este es un algoritmo de ordenamiento que funciona de la siguiente manera: 
Se recorre la lista de izquierda a derecha y se hace swap si algún elemento izquierdo es mayor que el elemento a su derecha. Al terminar una iteración se garantiza que el elemento más a la derecha es el mayor de toda la lista. Luego, se procede a repetir el algoritmo tantas veces como elementos hallan en la lista. Finalmente, la lista queda ordenada.

### RadixSort

* Este algoritmo de ordenamiento se ejecuta de la siguiente manera: 
Mediante otro algoritmo de ordenamiento, se ordena la lista (de números) tomando en cuenta solo el dígito menos significativo. Luego se vuele a ordenar tomando en cuenta el siguiente digito menos significativo, y así sucesivamente hasta lograr ordenar toda la lista.

### Algoritmo para agregar una palabra a un árbol binario

* Se empieza por la cabeza del árbol; si la palabra es mayor a la cabeza, se agrega en el subárbol derecho; si la palabra es menor a la cabeza, se agrega al subárbol izquierdo; si la cabeza es igual a la palabra, entonces ya está agregado; si la cabeza es nula, entonces se crea un nuevo nodo que contenga a la palabra que se quiera agregar. 
Este proceso se repite recursivamente cuando se va a agregar al subarbol izquierdo o derecho.


### Algorimo para buscar una palabra en un árbol binario

* Este algoritmo es muy similar al anterior:

* Se empieza por la cabeza del árbol; si la palabra es mayor a la cabeza, se busca en el subárbol derecho; si la palabra es menor a la cabeza, se busca en el subárbol izquierdo; si la cabeza es igual a la palabra, entonces ya se encontró el nodo donde esta se encuenta. Si la cabeza es nula, entonces no está la palabra en el árbol.
Este proceso se repite recursivamente cuando se va a buscar en el subarbol izquierdo o derecho.

