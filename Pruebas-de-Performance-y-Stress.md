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

## Resultados:
Una de las primeras cosas que se pueden observar es que la aplicación se comporta de manera aceptable hasta al rededor de las 450 conexiones respondiendo con un promedio de 750 ms. Al aumentar la cantidad de conexiones el tiempo de respuesta sube abruptamente hasta alcanzar valores inaceptables en una aplicación.
Con respecto a la memoria su uso es normal, todo lo contrario al uso de cpu que cuando llega al tercer minuto alcanza casi el 100% de uso.


![STRESS](https://image.ibb.co/n5eruy/stress.png)

## Memoria:
![MEMORIASTRESS](http://gorgon.nr-assets.net/image/124a44d5-0e4e-44fd-a5ab-b222901c541b?type=area)

## CPU:
![CPUSTRESS](http://gorgon.nr-assets.net/image/94dcdec6-2595-45f7-ba45-1b1d5d7ea590?type=area)


# Se agregan más recursos a la aplicacion

Para jugar un poco con la aplicación y la configuración de docker le agregamos un CPU más para ver si el rendimiento variaba de forma significativa.
Por lo que realizamos la misma prueba de stress pero con esta nueva configuración.

## Resultados:
Comparando estos resultados con los que arrojo la prueba de stress con un solo cpu las mejoras son notables:
Mientras que en la primer prueba el pico de respuesta es de 2300 ms en este caso solo llega a 1000 ms, ademas de que mejora notablemente el tiempo de respuesta en todos los minutos que se le agregan conexiones.

También se puede ver que el uso de CPU baja, llega a un pico del 90% de uso mientras que en el primer caso llegaba casi al 100%.  


![STREES2CPU](https://image.ibb.co/hHPqnJ/STRESS2_CPU.png)
![MEMORIASTRESS2CPU](http://gorgon.nr-assets.net/image/ea81363c-9c61-4419-a8ff-b5e89df5f9cd?type=area)
![CPUSTRESS2CPU](http://gorgon.nr-assets.net/image/0369afc0-93a9-41bd-86a9-f2cd2a132157?type=area)


# Conclusiones

Luego de estas pruebas las conclusiones que se pueden sacar son que con una configuración de docker con pocos recursos responde de buena manera, soportando el flujo normal que puede llegar a tener esta app. Por otro lado al aumentar los recursos de la app, ésta se comporta mucho mejor y esto sin despilfarrar recursos, tan solo con 2 core y 2 gb la app soporta al rededor de 500 conexiones concurrentes en 10 minutos respondiendo al rededor de 800ms con 4000rpm.
Comparando las 2 configuraciones que probamos nos quedamos con la segunda, soporta muchos mas alumnos respondiendo de mejor manera y más request.
