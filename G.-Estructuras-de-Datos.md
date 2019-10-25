# Árbol Binario
Los árboles binarios son estructuras de datos muy similares a las listas doblemente enlazadas, en el sentido que tienen dos punteros que apuntan a otros elementos, pero no tienen una estructura lógica de tipo lineal o secuencial como aquellas, sino ramificada.  
\
También se suele dar una definición recursiva que indica que es una estructura compuesta por un dato y dos árboles. Este tipo de árbol se caracteriza porque tienen un vértice principal y de él se desprende dos ramas. La rama izquierda y la rama derecha a las que también se les conoce como subárboles.
\
\
Un árbol es una estructura de datos jerárquica, es decir, la forma en la que se conectan los elementos permite identificar niveles de importancia, donde cada nodo tiene a lo sumo dos nodos.
\
Un árbol binario de la búsqueda (BST) cumple la condición:
* El hijo derecho es mayor que la raíz.
* El hijo izquierdo es menor que la raíz.
* Estas condiciones se cumplen en cualquier parte del árbol.
\
Un BTS provee búsquedas rápidas y eliminaciones/inserciones eficientes. Para este proyecto, esta funcionalidad de los árboles binarios será determinante para indexar y encontrar las palabras y frases que el usuario ingrese para la búsqueda. 
\
\
![arbol](https://user-images.githubusercontent.com/48873181/67548826-1a7c0580-f6c0-11e9-8c9d-d85d37837cd8.png)

# Lista Doblemente Enlazada
Una lista doblemente enlazada es una lista lineal en la que cada nodo tiene dos enlaces, uno al nodo siguiente, y otro al anterior.
\
Las listas doblemente enlazadas no necesitan un nodo especial para acceder a ellas, pueden recorrerse en ambos sentidos a partir de cualquier nodo, esto es porque a partir de cualquier nodo, siempre es posible alcanzar cualquier nodo de la lista, hasta que se llega a uno de los extremos. Sin embargo, en este tipo de estructura resulta fundamental mantener siempre una cabeza o primer nodo, y una cola o nodo final.
\
Para este proyecto, esta funcionalidad es de gran importancia para recorrer y evaluar la lista de los componentes del circuito. Todos los nodos de la lista son de tipo Gate y poseen referencias tanto a sus antecesores como sucesores.
\
\
![listdobl](https://user-images.githubusercontent.com/48873181/65367449-17888380-dbef-11e9-982c-09cc8f48bfce.gif)