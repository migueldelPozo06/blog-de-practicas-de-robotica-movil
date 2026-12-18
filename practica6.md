# Practica 6 Localización de un robot usando el algoritmo de MonteCarlo adaptativo

## Objetivo
El objetivo de esta practica es localizar de manera aproximada la posición de un robot aspiradora en el mapa, para ello se va a usar el algoritmo de MonteCarlo, que consiste en generar partículas y mantener las que mas se aproximen a las distancias del laser del robot.

## Problema planteado
El problema planteado en esta practica es programar el algoritmo de MonteCarlo aplicado al robot proporcionado, es decir es necesario programar la generación y el movimiento de las partículas, ademas del calcular las distancias que tendría el laser desde cada partícula de manera teórica, y mantener solo las partículas que mas se aproximen a esas distancias, utilizando el algoritmo de ruleta y calcular la media de la posición de todas esas partículas, por ultimo es necesario programar un algoritmo que aumente o disminuya el numero de partículas para disminuir el coste computacional.

## Solución propuesta
Como solución se ha propuesto seguir los siguientes pasos:
* 1º Generar partículas: Como primer paso se generan las partículas iniciales, en posiciones del mapa aleatorias cercanas a la posición aproximada proporcionada por la odometria.
<img width="854" height="302" alt="imagen" src="https://github.com/user-attachments/assets/22e386dd-ca72-4331-b4ca-77960fd4e722" />

* 2º Actualizar la posición de las partículas: Utilizando la odometria, es posible mover las partículas la misma distancia y angulo con la que el robot se ha desplazado añadiendo un pequeño ruido al movimiento para poder corregir las pequeñas variaciones que añade la odometria, aunque el movimiento oscile al separarse la estimación de la posición real. 
* 3º Calcular el peso de cada partícula: Calculando el valor estimado que tendría el laser desde cada partícula, es posible saber si una partícula es muy próxima a la posición del robot o no, por tanto a las partículas que se estimen que están mas cerca de la posición del robot se les da un peso mayor y a las partículas que tengan una estimación peor se les da menos peso.
* 4º Adaptar el numero de partículas: Cuando la dispersión de las partículas es muy alta se aumenta el numero, ya que eso quiere decir que las partículas están muy separadas, aumentando el numero de partículas la dispersión disminuye, si la dispersión es baja quiere decir que las partículas están a muy poca distancia, eso quiere decir que están muy concentradas en un punto y se puede disminuir el numero ya que no se necesitan tantas partículas cuando están muy concentradas.
* 5º Re muestreo de los pesos de las partículas: Cuando el numero de partículas disminuye de un umbral o el numero de partículas ha cambiado en el paso anterior es necesario re calcular el peso de cada partícula para dar mas peso a las partículas para las cuales es mas probable estar cerca o en la posición real del robot.
* 6º Recuperación ante perdidas de la posición: Si la dispersión es muy elevada o hay muy pocas partículas efectivas o  el error del laser teórico de la mejor partícula respecto al laser del robot, se suma uno a un contador, cuando este contador supera un umbral de forma seguida, se ejecuta la recuperación, que consiste en generar nuevas partículas con posición global aleatoria y se seleccionan solo las partículas que menos error tienen respecto al laser del robot.
<img width="938" height="1335" alt="imagen" src="https://github.com/user-attachments/assets/059f0c78-84cc-4881-a17a-2eed51dcd234" />

## Demostración
[Demo Practica 6](https://youtu.be/Zf1yI8DMzT8)  
[Demo recuperacion Practica 6](https://youtu.be/5vxHXigcfJ8)  

## Problemas de la practica y soluciones
* 1 Problema: El rendimiento computacional del programa era bastante bajo, el programa no llegaba a ejecutarse a 30hz, para arreglarlo se han implementado las diferentes técnicas:
	* Para ordenar las partículas por su peso de mayor a menor peso se utilizaba un algoritmo simple de ordenación de tiempo cuadrático O(N²), pero utilizando sort, se ha conseguido mejorar el tiempo de ejecución.
 
	* Se ha reducido el numero de rayos calculados de manera teórica de 180 mediciones a solo 20. Con 20 rayos se ha conseguido una aproximación bastante cercana a la posición del robot.

	* Dependiendo de la dispersión de las partículas, se aumenta o disminuye el numero de las partículas, así no se hacen tantos cálculos cuando las partículas están muy concentradas.

	* Para el angulo de cada elemento del array de las medidas del laser se ha creado una constante que almacena todos los ángulos, para evitar calcular los ángulos cada vez que se hacen mediciones del laser.

	* Algunos valores que se mantienen constantes como algunos ángulos también se calculan una vez dentro de las funciones correspondientes, en vez de calcularlos en cada iteración de los bucles de cada función.

* 2 Problema: Las partículas pasado un tiempo dejan de converger, para solucionarlo se ha implementado una recuperación basada en la dispersión y el numero de partículas, cuando la dispersión es muy alta o el numero de partículas efectivas es muy baja, se insertan partículas aleatorias, con esto se consigue volver a obtener partículas que mas se aproximen a la lectura del laser del robot, ademas se ha aumentado el numero de partículas debido a que el rendimiento del programa se ha mejorado.


## Conclusiones
Como conclusión en este trabajo se ha implementado un algoritmo de MonteCarlo para poder estimar la posición del robot utilizando unicamente la odometria que no proporciona la posición del robot perfectamente y el laser que indica como de próximas a la medición que tiene el laser del robot están las partículas generadas.
