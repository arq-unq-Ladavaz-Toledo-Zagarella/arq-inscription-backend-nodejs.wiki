# Casos de prueba:

Consideramos que hay unos 300 alumnos en TPI que realizan la encuesta de preincripción. Por lo que las pruebas las hicimos con esa cantidad de "alumnos".
Para esto simulamos lo que hace el alumno y las consecuencias de lo que hace dentro de la app:
* Se logea
* Se carga su encuesta
* Carga los datos y los envía.

# Prueba de performance:
Durante 10 minutos 300 alumnos completan la encuesta de preinscripción.

![Performance](https://image.ibb.co/iT8izy/performance.png)

# Prueba de stress:
Abrimos 2000 conexiones que durante 10 minutos están haciendo la preinsciprción.

![Stress](https://image.ibb.co/hO9vCJ/stress.png)

Datos sobre CPU y memoria:

![StressCPU](https://image.ibb.co/jQ116d/CPUStress.png)


![StressMemory](https://image.ibb.co/nqh2CJ/memory_Stress.png)

