# Perfilamiento dispositivo 2 Samsung Galaxy A22

- Versión: Android 13 (Tiramisu)
- RAM: 4GB
- Viewport: 384x719

Autor análisis: Robert Castro

## Estadísticas

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/faccd791-da53-4962-b0ba-d4d7fe03898a)

### Estadísticas de CPU

En cuanto a CPU muestra un uso significativo fluctuando entre 50% y 90%, con múltiples hilos de renderizado activos y constantes tareas en el hilo principal, con lo cual sugiere que hay una carga relativamente importante a tener en cuenta. Para mejorar el rendimiento, se podría optimizar las tareas del hilo principal, reduciendo el uso de hilos de renderizado, realizar un profiling detallado para identificar y optimizar funciones de alto consumo de CPU.

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/b1a22dd3-5e01-4c15-8d14-83e9c7c47985)

### Estadísticas de memoria

En cuanto al uso de memoria, se incrementa conforme se hace el uso de la misma, comenzando en aproximadamente 64 MB y alcanzando alrededor de 180 MB, lo que puede indicar que hay oportunidad de mejora en cuanto a consumo de memoria. Gran parte parte de la memoria utilizada está ocupada por objetos de Java/Kotlin y asignaciones nativas. Para mejorar el rendimiento se podría identificar objetos para asegurar la liberación de recursos cuando ya no se necesiten. 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/5cd96ab1-48d2-4c70-9953-f26a883a9e84)

### Desempeño Network

En cuanto a red muestra picos de actividad en el tráfico de red con periodos de inactividad, los cuales resultan normales en el uso de una aplicación. Solicitudes a rutas como "albums" y "comments" con tamaños de datos relativamente pequeños y tiempos de respuesta variados entre 2 ms y más de 250 ms. La mayoría de las solicitudes tienen un estado de éxito 200, con lo cual se puede observar los mecanismos de caché implementados que mejoraron en cuanto al perfilamiento anterior. 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/f101cbc7-a9d1-4c2b-b5c7-8f26200b510a)

### Video ejecución en Samsung Galaxy A22

https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/e5f38e67-b613-4150-b0d4-06c91909727f






