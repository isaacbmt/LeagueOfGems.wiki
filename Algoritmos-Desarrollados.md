# Descripción de los algoritmos desarrollados:

1. _Algoritmo PRIM:_ Con un grafo conexo, no dirigido y ponderado, encuentra un subconjunto de las aristas que forman un árbol que incluya todos los vértices del grafo inicial, donde el peso total de las aristas es el mínimo posible (árbol de expansión mínima). Este es el primer algoritmo que utilizarán los soldados por parte del usuario.

2. _Algoritmo KRUSKAL:_ Es un algoritmo de la teoría de grafos para encontrar un árbol recubridor mínimo en un grafo conexo y ponderado. Es decir, busca un subconjunto de aristas que, formando un árbol, incluyen todos los vértices y donde el valor total de todas las aristas del árbol es el mínimo. Si el grafo no es conexo, entonces busca un bosque expandido mínimo (un árbol expandido mínimo para cada componente conexa).
El algoritmo de Kruskal es un ejemplo de algoritmo voraz.
Un ejemplo de árbol expandido mínimo. Cada punto representa un vértice, el cual puede ser un árbol por sí mismo. Se usa el Algoritmo para buscar las distancias más cortas (árbol expandido) que conectan todos los puntos o vértices.

3. _Algoritmo DIJKSTRA:_ Para el problema de la ruta corta tenemos varios algoritmos, de los cuales varios los estamos viendo en este proyecto.
Una de las soluciones es el algoritmo de dijkstra este algoritmo es un algoritmo iterativo que nos proporciona la ruta más corta desde un nodo inicial particular a todos los otros nodos en el grafo. De nuevo, esto es similar a los resultados de una búsqueda en anchura. trabaja por etapas, y toma en cada etapa la mejor solución sin considerar consecuencias futuras. El óptimo encontrado en una etapa puede modificarse posteriormente si surge una solución mejor.

4. _Algoritmo PATHFINDING:_ su principal objetivo es encontrar el mejor camino posible de un punto inicial a un punto final. Se utilizó este algoritmo en la pantalla 5 (final) para brindarle movimiento a los soldados del jugador. Es el algoritmo más óptimo de los mencionados anteriormente.

5. _Algoritmos Genético:_ Es un algoritmo que tiene como objetivo mejorar paulatinamente las criaturas (enemigos). Por cada oleada de enemigos (defensores) se eligen los mejores prototipos para posteriormente generar oleadas de individuos con mejores características. Este tipo de algoritmos se basan en el principio de selección natural de Darwin para elegir los mejores especímenes y utilizarlos para crear la siguiente generación con mejores individuos.

