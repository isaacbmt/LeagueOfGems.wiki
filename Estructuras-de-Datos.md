# Estructuras de Datos desarrolladas:


* * **Clase Nodo:**

 **Atributos:**

* **Node<T> next:** Es un puntero de tipo Node que apunta a otro Nodo.

* **T data:** Es un atributo template que almacena el valor que guarda cada nodo.


**Métodos:**

* **Node(T data):** Es el constructor de la clase y recibe un parámetro “data” el cual será el dato que almacena el Nodo.

* **void setNext(Node<T> *next)**: Este método recibe un parámetro de tipo Node y el atributo “next” (el cual es un puntero) se referencia a este objeto de tipo Node.

* **Node<T> getNext():** Con este método se obtiene el Nodo al que referencia el puntero next. Retorna un puntero al siguiente nodo.

* **T getData():** permite obtener el valor del dato que almacena el Nodo en su atributo data. Retorna el dato.

* **void setData (T data):** permite asignar un valor al atributo “data”.

* **~Node():** destructor de la clase Node.

---

* * **Clase LinkedList**
    
**Atributos:**

* **int size:** Representa tamaño de la lista.
* **Node<T> head:** En un atributo de tipo Node que actúa como un puntero al inicio de la lista.

**Métodos**

* **LinkedList():** Es el constructor de la clase LinkedList. Inicia el atributo size en 0 y head en nullptr.

* **void add(T data):** Método que agrega un nuevo nodo a la lista asignándole el parámetro data como dato al nodo que se agrega a la lista. Aumenta en 1 el valor del atributo size.

* **void remove (T index):** Tiene como función remover un nodo de la lista dado el parámetro index el cual indica la posición de la lista que se quiere remover. Disminuye en 1 el valor del atributo size.

* **T get (int index):** Obtiene el valor del nodo ubicado en la posición indicada por el parámetro index en la lista. Retorna el valor del nodo.

* **void set_Data(int index,T data):** A partir del parámetro index busca la posición indicada por este en la lista y modifica el dato del nodo en esa posición de la lista por el parámetro data.

* **int length():** Determina la longitud de la lista. Obtiene el valor del atributo size.

---

* * **Clase AlgoritmoGen**

**Atributos**

* **LinkedList<int> temporal:** Es un puntero de tipo LinkedList que almacena datos de tipo entero.

* **LinkedList<LinkedList<int>> oleada:** Es un puntero de tipo LinkedList que almacena datos de tipo LinkedList que a su vez almacena valores de tipo entero. 

* **LinkedList<int> ListaOleadas:** Es un puntero de tipo LinkedList que almacena datos de tipo LinkedList cuyos datos son listas de tipo LinkedList con valores enteros dentro.

* **int fitness:** Es el valor meta al que deben llegar las mejoras de las criaturas en el juego.

**Métodos**

* **AlgoritmoGen():** Es el constructor de la clase AlgoritmoGen. Inicializa los atributos temporal, oleada, ListaOleadas, y asigna un valor inicial de 0 al atributo fitness.

* **LinkedList<int> SeleccionaMejores (LinkedList<LinkedList<int>> lista):** Es el encargado de seleccionar las mejores criaturas de cada oleada que se produce. Retorna un lista de tipo LinkedList con valores de tipo int dentro.

* **LinkedList<LinkedList<LinkedList<int>>> CreaOleadas():** Este método es el encargado de crear las oleadas de enemigos para los distintos niveles del juego. Retorna una lista de tipo LinkedList que almacena una lista tipo LinkedList que a su vez guarda otra lista LinkedList con valores de tipo int dentro.

* **int suma_caracteristicas(LinkedList<int> lista):** Por cada mejor generación que se produce se toman esas características y se suman para comparar con el atributo fitness de la clase, el cual es la meta a alcanzar cuando se suman las características del mejor individuo de la generación. Retorna el valor de la suma obtenida.

* **LinkedList<int> Mutaciones (LinkedList<int> lista):** Es el encargado de tomar la lista del mejor especimen de cada generación y alterar de manera aleatoria sus características. Retorna una lista de tipo LinkedList conformada por enteros que representan las mutaciones de las características.

* **void Imprimir_listaTmp(LinkedList<LinkedList<int>> lista):** Muestra en pantalla los valores almacenados en una lista de tipo LinkedList que almacena lista de LinkedList con valores enteros dentro.

* **void Imprimir_lista(LinkedList<int> lista):** Muestra en pantalla los valores almacenados en una lista de tipo LinkedList con valores enteros dentro.