El siguiente análisis de perfilamiento es sobre el siguiente emulador:

Versión: Android 12 (Snow Cone)
Autor análisis: Jhon Freddy Puentes


# Estadísticas generales
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/cee70310-b14c-42e7-a151-7f44ff165e7b)


# Estadísticas de CPU
En términos de CPU, podemos observar que:
1. No consume mas del 22% de la CPU asignada.
2. Al usar mas la app y su features, le CPU baja a 10% y se estabiliza. Creemos que es por el caching que tiene este comportamiento.
3. Al usar varios featrues continuamente, vemos que cuando hay peticiones a la red, la CPU fluctúa de 6% a 10%

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/4b50ebb5-45e4-4d1e-9266-7c40c6822109)


# Estadísticas de memoria
En términos de memoria, observamos que:
1. Al iniciar la App, se consume alrededor de 150MB en el solo arranque durante 2.45 segundos. Esto puede ser por el esfuerzo necesario para poner los recursos como iconos, fuentes y demás en la memoria.
2. Hay pequeños  picos y valles en cada interacción del usuario que superan los 128MB.
3. Es necesario seguir mejorando el consumo de memoria. Ya que 128MB es alto.

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/a9554cb0-9e7b-44d0-a15b-d7d9557c49ac)



# Desempeño Network
El el siguiente grafico se observa:
1. Hay unos picos mas alto que otros. Lo que concluimos es que corresponde al tamaño de request y response de los servicios ya que hay servicios con menos contenido que otros. Es lo que vemos con 4.2KB/s (en azul)
2. Después de un segundo llamado los picos son mas bajos, lo que indica la presencia de un caching que evita sacar llamados al exterior.
3. Cuando se estabiliza el trafico de red, los números con de 0.5KB/s en promedio.

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/1e75682b-7051-4797-9809-f450c6c5195a)


