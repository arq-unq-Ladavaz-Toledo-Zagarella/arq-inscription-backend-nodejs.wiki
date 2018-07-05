# Casos de prueba:

Consideramos que hay unos 300 alumnos en TPI que realizan la encuesta de preincripción. Por lo que las pruebas las hicimos con esa cantidad de "alumnos".
Para esto simulamos lo que hace el alumno y las consecuencias de lo que pasa dentro de la app:
* Se logea
* Se carga su encuesta
* Carga los datos y los envía.

# Configuracion de ambiente:
* App:
  * 1 core
  * 2gb de memoria

* Base:
  * 1 core
  * 2gb de memoria


# Prueba de performance:
Durante 10 minutos se abren 200 conexiones concurrentes que hacen la encuesta.Como resultado podemos ver que responde entre 80 y 100 ms con alrededor de 421 rpm. Vemos también que la memoria se comporta bien, pero no tanto el rendimiento del cpu que por momentos llega al 90% de uso.

![Performance](https://image.ibb.co/cuF6cJ/Performance.png)

## Memoria:
![Memoria](https://image.ibb.co/d3qNHJ/memoria_Performance.png)

## CPU:
![Performance](https://image.ibb.co/c9viPy/cpu_Performance.png)

# Prueba de stress:
En esta prueba se aumentaron la cantidad de conexiones cada un minuto hasta llegar a un pico para luego ir bajandolos:

* 1 MIN : 300 conexiones
* 2 MIN : 600 conexiones
* 3 MIN : 1200 conexiones
* 4 MIN : 600 conexiones
* 5 MIN : 300 conexiones

Resultados:
Una de las primeras cosas que se pueden observar es que la aplicación se comporta de manera aceptable hasta al rededor de las 450 conexiones respondiendo con un promedio de 750 ms. Al aumentar la cantidad de conexiones el tiempo de respuesta sube abruptamente hasta alcanzar valores inaceptables en una aplicación.
Con respecto a la memoria su uso es normal, todo lo contrario al uso de cpu que cuando llega al tercer minuto alcanza casi el 100% de uso.


![STRESS](https://image.ibb.co/n5eruy/stress.png)

## Memoria:
![MEMORIASTRESS](http://gorgon.nr-assets.net/image/124a44d5-0e4e-44fd-a5ab-b222901c541b?type=area)

## CPU:
![CPUSTRESS](http://gorgon.nr-assets.net/image/94dcdec6-2595-45f7-ba45-1b1d5d7ea590?type=area)
Datos sobre CPU y memoria:



