# Practica 5 Robot que se construye un mapa (de rejilla y probabilístico) en un almacén industrial

## Objetivo
El objetivo de esta practica es crear un mapa de rejilla, es decir una matriz donde cada posición corresponde con una posición en el mapa y su valor sera la probabilidad de que se encuentre un obstáculo o no en esa celda, el resultado siempre sera mayor a 0 (certeza absoluta de que no hay nada) y menor a 1 (certeza absoluta de que hay algo), en este caso se esta hablando de probabilidades clásicas, pero para este proyecto se van a utilizar log-odds, que permiten transformar las probabilidades en logaritmos, por tanto a la hora de multiplicar probabilidades se convierten en sumas (propiedad de los logaritmos log(a*b) = log(a) + log(b)). 
Ademas también se ha necesitado desplazar el robot a lo largo del mapa, para ello se ha desarrollado una solución con un movimiento de tipo cortacesped.
Por ultimo es necesario saber o aproximar cuando se ha terminado de pintar el mapa, para ello también se ha proporcionado una solución.

## Problema planteado
El problema planteado en esta practica ha sido crear el algoritmo necesario para poder generar el mapa, ademas del movimiento, que se han necesitado varios ajustes hasta que se ha conseguido un movimiento que completa aproximadamente un 95% del mapa, con un movimiento tan sencillo como el del cortacesped no es posible garantizar que se pinte todo el mapa pero si un gran porcentaje.

## Solución propuesta
La solución propuesta para la resolución del ejercicio es la siguiente, dividida en tres partes diferenciadas: 

* 1. Creación del mapa: Para la creación del mapa se ha decidido utilizar, el lidar, lo que se hace es obtener las medidas de todas las lecturas del láser, y comprobar cuales son menores de un rango, las que superan ese rango no se tienen en cuenta. Después de obtener las lecturas del lidar lo que se hace es obtener para cada rayo la posición de las celdas por donde ha pasado utilizando la siguiente formula:

        ```cpp
        x = x_start + t * (x_dest - x_start)
        y = y_start + t * (y_dest - y_start)
        ```
        Donde: x e y son las posiciones de cada elemento en cada instante t.
             x_start e y_start, son las posiciones del robot obtenidas con odometria.
             x_dest e y_dest, son las posiciones de los valores que alcanza el lidar (menor a la distancia 	máxima) en el mapa.

        Teniendo ahora acceso a todas las celdas que están atravesadas por un láser, se realiza el siguiente criterio. Si la distancia obtenida es menor a la distancia máxima del láser, se multiplica cada           celda por el log-odd de 0.3, es decir log(0.3/0.7), hasta llegar a la distancia máxima obtenida que sera multiplicada por el log-odd de 0.7, es decir log(0.7/0.3).
        Para comenzar se inicializa todo el mapa a 0.5 que corresponde con la incertidumbre y su log-odd es log(1) = 0.

        Ademas no se toman muestras constantemente, ya que si se toman muestras cada cierto tiempo se puede decir que las medidas son independientes y así poder multiplicarlo, si tomáramos medidas                   constantes no serian tan independientes y seria necesario restar la intersección entre las dos probabilidades.

* 2. Movimiento del robot: Para el movimiento del robot se ha decidido programar un movimiento sencillo basado en el movimiento de un cortacesped, que consiste en una maquina de estados con el siguiente movimiento:  
Avanza en linea recta hasta un obstáculo, cuando llega a un obstáculo gira 90º, y avanza un poco, después vuelve a girar 90º y sigue avanzando, después cambia el sentido de giro y y vuelve a repetir         este algoritmo. 

<img width="943" height="798" alt="imagen" src="https://github.com/user-attachments/assets/adb74830-548e-4c1d-898f-320093f3be81" />

* 3. Criterio de finalización: Para saber si se ha terminado de pintar el mapa, se ha utilizado un criterio que consiste en contar las casillas que han tomado valores diferentes de la incertidumbre y si sobrepasa un umbral cuenta una muestra, pasadas ciertas muestras se puede considerar que se ha terminado la exploración, aunque esto es una aproximacion ya que si lleva mucho tiempo sin detectar nuevas celdas porque se ha quedado mas tiempo en una zona ya explorada, en las pruebas realizadas termina completando un buen porcentaje del mapa.

## Demostración
[Demo Practica 5 sin ruido](https://youtu.be/ICRuKPm1khE)  
[Demo Practica 5 con ruido medio](https://youtu.be/2YQxbp_jzGc)  
[Demo Practica 5 con ruido alto](https://youtu.be/oHimgS99RYU)

## Problemas de la practica y soluciones
En la practica se han encontrado varios problemas:
1. Un problema fue intentar recorrer las celdas con el valor final del laser, para ello se implementa al principio un algoritmo de DFS, pero no garantizaba ir en linea recta, por tanto luego se opto por las ecuaciones escritas.

2. Otro problema con el sistema para obtener las medidas del laser, era que los valores infinitos rompían el algoritmo, para ello se estableció un limite que hace que las medidas mas alejadas de esa distancia no se tengan en cuenta y se considere espacio libre hasta la distancia máxima.

2. Un problema con el movimiento del robot, es que había esquinas para las cuales el robot no era capaz de seguir, para ello lo que se hace es cambiar el sentido de giro si en el estado MOVE se ha detectado un obstáculo, evitando los posibles bloqueos en las esquinas.

3. Por ultimo, otro problema es que el robot paraba de explorar con alrededor de un 50% del mapa completado, para ello se ha aumentado el numero de regiones sin incertidumbre, y ahora completa alrededor de un 90%-95%, lo cual es mas aceptable.

## Conclusiones
En conclusión, en esta practica se ha implementado un robot que navega por un almacén con un algoritmo de movimiento de un cortacesped, y cada cierto tiempo toma una muestra del mapa para así poder tener la independencia entre sucesos necesaria, cuando el algoritmo detecta varias regiones sin incertidumbre termina, aunque no garantiza pintar todo el mapa si que suele completar un porcentaje alto en un tiempo de unos 10 a 15 minutos. Ademas se ha hecho la prueba sin ruido en la odometria obteniendo el siguiente mapa:  
<img width="586" height="372" alt="imagen" src="https://github.com/user-attachments/assets/b3f07314-185d-4efc-bd57-fd7008a8bb85" />

Y con odometria con ruido obteniendo el siguiente mapa:  
<img width="586" height="372" alt="imagen" src="https://github.com/user-attachments/assets/7730e35e-6b44-4ec0-9986-ddca402c6438" />

Por ultimo este seria el mapa con odometria con mucho ruido:
<img width="586" height="372" alt="imagen" src="https://github.com/user-attachments/assets/6d02a6b4-d0f6-4a8b-ba1a-71fd5a31a43e" />

Y como se puede observar el hecho de añadir ruido hace que el mapa ya no coincida con el entorno, ya que se puede observar que la posicion real del robot y la que da la odometria son muy diferentes provocando que se pinten zonas del mapa que realmente no estan en el entorno.
