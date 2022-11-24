Actividad 1.1

La actividad  1.1 consiste en determinar el speedup para el programa del cálculo de π con 1x109 con 4, 15, 20, 35, 50, 100, 150 threads.
*Ejecución en Laptop con Windows 10
El tiempo obtenido con 1 thread fué de 6.516

![image](https://user-images.githubusercontent.com/100945720/203866393-f7c2f925-c672-47a2-99a4-54a445983eff.png)

Gráfica de los resultados de los cálculos
![image](https://user-images.githubusercontent.com/100945720/203866512-9f2c92f6-46de-4600-a1b0-cb247ec01dbf.png)

De acuerdo a los resultados observamos que mientras más aumenten los threads el tiempo de espera disminuye considerablemente, sin embargo ocurre un caso particular que al usar solo un thread el tiempo es mayor que con 4, esto puede ser a causa de las aplicaciones que se ejecutan de manera paralela y simultánea en el sistema operativo.
Lo que estamos midiendo es la latencia o tiempo de respuesta, que es el tiempo utilizado para completar alguna tarea, en este caso se ha medido en segundo lo que nos lleva al ancho de banda que es el trabajo realizado en cierta unidad de tiempo (segundos).
