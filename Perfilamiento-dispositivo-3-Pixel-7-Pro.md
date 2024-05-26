# Perfilamiento Emulador Pixel 7 Pro Tiramisu

Autor análisis: Maria Alas

El siguiente análisis de perfilamiento es sobre el siguiente emulador:

- Versión: Pixel 7 Pro (Tiramisu)

![Screenshot 2024-05-12 at 5 18 26 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/92143664-c31b-4f0a-bf13-9910c38d9689)


## Estadísticas de desempeño CPU y memoria
Se observan 1 pico del uso de CPU por parte de la aplicación de un 100%, 7 picos rondan un 70% del uso del CPU, la mayor parte del tiempo el CPU se encuentra por debajo del 50% de uso:

![Screenshot 2024-05-12 at 5 24 45 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/cbc6a86c-8c22-4316-83d8-0717c29c53be)


### Estadísticas de CPU

La gráfica muestra que los picos del CPU se generan tiempo después de los eventos, que la aplicación utiliza un promedio del 50% de CPU. Adicionalmente se puede observar que se generan 52 threads de los cuales 4 son de la aplicación de Vinilos, el uso del CPU de la aplicación es alto, pero baja rápidamente cuando no se generan eventos. 

<img width="955" alt="Screenshot 2024-05-25 at 10 35 53 PM" src="https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/e325d18f-c005-494d-af39-bbac17183582">

### Estadísticas de memoria

Se observa que el uso de la memoria inicia por debajo de los 80MB y al iniciar la aplicación aumenta a un 96MB, conforme se van ejecutando los eventos esta sigue aumentando hasta estar por debajo de los 160MB, manteniendose constante en 130MB.

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/00eeddab-e0f7-419e-a0c1-863dbd8144b5)

### Desempeño Network

Se observa un pico de aproximadamente 1MB de la red al iniciar el uso de la aplicación, el mismo aumento bastante con respecto a la Iteracion2, en este caso se tiene más información almacenada en la base de datos de la aplicación. 
El uso de la red no es excesivo y en la mayor parte del tiempo se mantiene bajo.  

<img width="1408" alt="Screenshot 2024-05-25 at 10 45 26 PM" src="https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/27b2c41a-c75b-48f2-a814-b86066545af0">

### Video ejecución:

https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/152e0822-ed21-467e-b1fa-6ce25b967f7a










