# Perfilamiento (Iteración 3) dispositivo 1 Pixel 8 Pro Android Vanilla Ice Cream

Autor análisis: Daniel Gámez

El siguiente análisis de perfilamiento es sobre el siguiente emulador ya sobre las últimas modificaciones realizadas en la iteración 3: 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/9a8a0405-a120-4490-9135-9b91e93d63b0)


## Estadísticas de desempeño CPU y memoria

Se observa un comportamiento donde el uso de CPU no supera el 50% y la memoria no supera los 260 mb de uso. Estas estadísticas junto con la inspección directa de la aplicación indican que se puede usar con normalidad por parte del usuario: 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/5313d345-27bb-4d5f-95e9-39b0dd649710)

## Estadísticas de CPU

En cuanto al uso de la CPU se observa como el número de thread aumenta desde que se inicia el uso hasta llegar a un número aproximadamente de 50. Sin embargo son 2 threads los que usa principalmente la aplicación: 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/395768f1-c373-4dea-a96a-99accda5fd68)


## Estadísticas de memoria 

En el análisis detallado de la memoria se observa que alrededor del 40% del uso se va en otros procesos (área gris). Este comportamiento se debe analizar y revisar si en los ejercicios en los otros simuladores también se observa. En cualquier caso es una mejora con respecto al ejercicio de perfilamiento de la iteración anterior donde se observaba que el uso era de 50% para otros recursos:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/65aa028d-ed72-4413-abe5-a5aedb18f6c6)


## Estadísticas de desempeño Network

En cuanto al nework, se observa como a medida que se va usando la app hay un uso uniforme de la información enviada y recibido por parte de la aplicación no se observa comportamiento preocupante en este frente. Con respecto a la iteración pasada se observa un menor uso de recursos de red a causa del caché implementado en esta iteración. En la iteración anterior se observaban picos de hasta 600 Kb/s: 

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/cdfc5fa0-40ec-4b14-a58a-1342f2fd0869)



https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/1c947880-20e6-4c1d-878d-7be5ba7fd89c


