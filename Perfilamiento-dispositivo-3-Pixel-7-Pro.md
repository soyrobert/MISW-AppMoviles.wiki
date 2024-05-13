# Perfilamiento Emulador Pixel 7 Pro Tiramisu

Autor análisis: Maria Alas

El siguiente análisis de perfilamiento es sobre el siguiente emulador:

- Versión: Pixel 7 Pro (Tiramisu)

![Screenshot 2024-05-12 at 5 18 26 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/92143664-c31b-4f0a-bf13-9910c38d9689)


## Estadísticas de desempeño CPU y memoria
Se observan 6 picos del uso de CPU por parte de la aplicación, estos logran un uso de un 100% del CPU, la mayor parte del tiempo el CPU se encuentra por debajo del 50% de uso:

![Screenshot 2024-05-12 at 5 24 45 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/cbc6a86c-8c22-4316-83d8-0717c29c53be)


### Estadísticas de CPU

La gráfica muestra que los picos del CPU se generan tiempo después de los eventos, que la aplicación utiliza un promedio del 50% de CPU. Adicionalmente se puede observar que se generan 49 threads de los cuales 4 son de la aplicación de Vinilos, el uso del CPU de la aplicación es alto, pero baja rápidamente cuando no se generan eventos. 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/dc0c1610-a1c2-48b2-809a-49a391843afc)

### Estadísticas de memoria

Se observa que el uso de la memoria inicia por debajo de los 60MB y al iniciar la aplicación aumenta a un 96MB, conforme se van ejecutando los eventos esta sigue aumentando hasta estar por debajo de los 128MB. 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/00eeddab-e0f7-419e-a0c1-863dbd8144b5)

### Desempeño Network

Se observa un pico del uso del Network al ingresar a la lista de Albumes, una vez se detalla un Album que ya se había detallado, se observa un pico mas bajo, esto se realizo 2 veces. El cuarto pico (1,6kb) que se observa es porque se ingreso a un Album que no se había detallado posteriormente, luego se ingresa a un album que ya se había detallado y el uso del Network vuelve a bajar, y nuevamente se ingresa a un Album que no se había detallado y se observa de nuevo el pico, indicando que cuando la información que se accesa es nueva se generan estos picos, si no el uso del network se ronda por los 0,5kb 
![Screenshot 2024-05-12 at 5 49 53 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/65b7e7cc-ced8-4ea3-b5d1-eaf9b254f3a1)


### Video ejecución:

https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/9d5cec86-dd66-493f-9625-de2ce85516c0










