# Planificación y Administración del Proyecto:
Lista de features e historias de usuario identificados de la especificación

1. Como programador quiero definir 5 pantallas distintas con una 1 gema como objetivo principal.
2. Como usuario quiero utilizar 15 soldados para cada pantalla. 
3. Como programador quiero utilizar los algoritmos : PRIM, KRUSKAL, DIJKSTRA y PATHFINDING para el movimiento de los soldados.
4. Como usuario quiero que los soldados ataquen y usen poderes.
5. Como programador quiero tener enemigos que defienden las gemas.
6. Como usuario quiero elegir entre tres tipos de dificultad.
7. Como programador quiero que los enemigos tengan barra de stamina.
8. Como programador quiero que los enemigos evolucionen al avanzar de pantalla.
9. Como usuario quiero seleccionar los poderes en una barra de ataque.
10. Como usuario quiero que al avanzar de pantalla se desbloquee un ataque.
11. Como programador quiero que los soldados tengan barra de stamina.
12. Como programador quiero que se regeneren los soldados al avanzar de partida.
13. Como programador quiero mostrar el movimiento de los soldados y el algoritmo utilizado.
14. Como programador quiero utilizar un joystick para jugar.
#
## Lista de Features:
***
1. Crear 5 pantallas distintas con una gema cada una.
* Utilizada por: Sistema.
* Frecuencia: Siempre usada.
* Criticalidad: Alta.
***
2. Definir 15 soldados que utilizará el jugador.
* Utilizada por: Usuario.
* Frecuencia: Siempre usada.
* Criticalidad: Alta.
***
3. Crear enemigos que protegen las gemas.
* Utilizada por: Sistema.
* Frecuencia: Siempre usada.
* Criticalidad: Alta.
***
4. Definir niveles de dificultad para los enemigos.
* Utilizada por: Usuario.
* Frecuencia: Poco usada.
* Criticalidad: Baja.
***
5. Crear barra de stamina para los enemigos.
* Utilizada por: Sistema.
* Frecuencia: Siempre usada.
* Criticalidad: Baja.
***
6. Desarrollar un algoritmos genético para los enemigos.
* Utilizada por: Sistema.
* Frecuencia: Poco usado.
* Criticalidad: Media.
***
7.Crear una barra de ataques para los soldados.
* Utilizada por: Usuario.
* Frecuencia: Siempre usada.
* Criticalidad: Media.
***
8. Diseñar sistemas de ataques.
* Utilizada por: Sistema.
* Frecuencia: Siempre usada.
* Criticalidad: Media.
***
9.Crear barra de stamina para los soldados.
* Utilizada por: Sistema.
* Frecuencia: Siempre usada.
* Criticalidad: Baja.
***
10.Establecer un Log de movimientos
* Utilizada por: sistema.
* Frecuencia: Poco usada.
* Criticalidad: Baja.
***
#
## Distribución de historias de usuario por criticalidad
"captura de pantalla 2018-10-28 a la s 12 19 57" src="https://user-images.githubusercontent.com/37353257/47621929-2b516580-dac4-11e8-9d72-728e85cd0684.png"

Descomposición de cada user story en tareas
1. Como programador quiero definir 5 pantallas distintas con una 1 gema como objetivo principal.

_Tareas:_

Crear 5 pantallas diferentes.

Establecer obstáculos (arbustos, bloques, árboles, etc) en el mapa.

Definir la ubicación de cada gema en las distintas pantallas.

2. Como usuario quiero utilizar 15 soldados para cada pantalla. 

_Tareas:_

Establecer 15 soldados que utilizará el usuario.

Asignarles una posición en la pantalla de juego.

Definir un comportamiento diferente para cada soldado.

3. Como programador quiero utilizar los algoritmos : PRIM, KRUSKAL, DIJKSTRA y PATHFINDING para el movimiento de los soldados.

_Tareas:_

Desarrollar los algoritmos PRIM, KRUSKAL, DIJKSTRA y PATHFINDING.

Implementar los algoritmos en el movimiento de los soldados en cada una de las pantallas en su respectivo orden.

Establecer el algoritmo al encontrar la gema en cada pantalla para la siguiente partida.

4. Como usuario quiero que los soldados ataquen y usen poderes.

_Tareas:_

Definir el modo de ataque básico de cada soldado.

Definir los poderes que van a tener los soldados.

Seleccionar el poder y que los soldados lo utilicen.

5. Como programador quiero tener enemigos que defienden las gemas.

_Tareas:_

Establecer la posición o el patrullaje de los enemigos.

Definir el modo de ataque de cada enemigo.

Establecer una cantidad básica de enemigos.

6. Como usuario quiero elegir entre tres tipos de dificultad.

_Tareas:_

Permitir al usuario escoger el nivel antes de comenzar el juego.

Definir un nivel Fácil que tenga 5 enemigos de más.

Definir un nivel Medio que tenga 10 enemigos de más.

Definir un nivel Difícil que tenga 20 enemigos de más.

7. Como programador quiero que los enemigos tengan barra de stamina.

_Tareas:_

Establecer una barra de stamina para cada uno de los enemigos.

Hacer que se muestre la barra de stamina encima de cada enemigo.

Hacer que se baje al recibir daño por parte de los soldados.

8. Como programador quiero que los enemigos evolucionen al avanzar de pantalla.

_Tareas:_

Diseñar rasgos para cada uno de los enemigos.

Desarrollar un algoritmo genético para los rasgos de los enemigos.

Mostrar el cambio de los enemigos al avanzar de pantalla.

9. Como usuario quiero seleccionar los poderes en una barra de ataque.
_Tareas:_

Definir diferentes poderes de ataque para los soldados.

Permitirle al usuario poder elegir entre esos ataques.

10. Como usuario quiero que al avanzar de pantalla se desbloquee un ataque.

_Tareas:_

Hacer que el usuario al avanzar de pantalla se le desbloqueen ataques.

Establecer dos ataques desbloqueados al iniciar el juego.

11. Como programador quiero que los soldados tengan barra de stamina.

_Tareas:_

Establecer una barra de stamina para cada uno de los soldados.

Hacer que se muestre la barra de stamina encima de cada soldado.

Hacer que se baje al recibir daño por parte de los enemigos.

12. Como programador quiero que se regeneren los soldados al avanzar de partida.

_Tareas:_

Hacer que los soldados se vuelvan a generar a 15 soldados después de cada partida.

13. Como programador quiero mostrar el movimiento de los soldados y el algoritmo utilizado.

_Tareas:_

Crear una minipantalla en la esquina inferior derecha.

Mostrar en esa minipantalla el camino que van dejando los soldados.

Mostrar el algoritmo que está utilizando para movilizarse.

Mostrar el estado de los soldados al llegar al objetivo con la leyenda “Soldados reunidos”.

Mostrar el estado de los enemigos al divisar enemigos con la leyenda “Enemigo se aproxima”.

14. Como programador quiero utilizar un joystick para jugar.

_Tareas:_

Programar el hardware para utilizarlo en el juego.

Mover y seleccionar con el cursor utilizando el joystick.
#
## Asignación de tareas a cada miembro del equipo

_Carlos Leahy:_
Investigará sobre los algoritmos de pathfinding llamados A* y Prim, y desarrollará una solución de estos algoritmos para implementarlos en el videojuego a realizar. 

_Isaac Benavides:_
Implementará la interfaz gráfica y se encargará del diseño de los personajes y del mapa, así como de desarrollar las animaciones de los movimientos y definir los ataques que serán capaces de realizar los personajes.

_Luis Mora:_
Se encargará de desarrollar los algoritmos de pathfinding Dijkstra y Kruskal, así como de adaptarlos al videojuego para la visualización del seguimiento de la ruta óptima.

_Sebastián Alba:_
Junto con Isaac desarrollará la interfaz gráfica, además se encargará de realizar un control remoto que permitirá controlar las acciones de los soldados haciendo el juego más interactivo.

_Gabriel Brenes:_
Se encargará tanto de desarrollar los algoritmos genéticos con los que se planea lograr que los enemigos mejoren sus diferentes características, así como de definir los rasgos que estos podrán mejorar con la finalidad de dar origen a una nueva cepa de enemigos con mayor fuerza.
