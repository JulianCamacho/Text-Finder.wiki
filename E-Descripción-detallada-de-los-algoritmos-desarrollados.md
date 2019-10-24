### Quicksort

Primero se elije un elemento central de la lista que se quiere ordenar, el cual se denomina pivote. Mediante dos indices (uno al inicio y otro al final de la lista) se recorre la lista, cuando un elemento es menor que el pivote se hace swap y se coloca a la izquierda del pivote, cuando un elemento es mayor que este se hace swap y se coloca a la derecha del pivote. Al final de esta iteración,  el pivote está en el lugar que le corresponde. 
Luego se separa la lista en dos, tomando como punto de quiebre el pivote, y a cada una de estas listas se les aplica el algoritmo recursivamente.

