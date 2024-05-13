El siguiente análisis de perfilamiento es sobre el siguiente emulador:

Versión: Android 12 (Snow Cone)
Autor análisis: Jhon Freddy Puentes


# Estadísticas generales
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/a352ab55-2253-496d-b577-bc3c92c8a449)


# Estadísticas de CPU
En términos de CPU, podemos observar que:
1. No consume mas del 17% de la CPU asignada.
2. al usar mas la app y su features, le CPU baja a 8% y se estabiliza. Creemos que es por el caching que tiene este comportamiento.
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/13412932-c070-4e61-8742-47fbf661e636)

# Estadísticas de memoria
En términos de memoria, observamos que:
1. Al iniciar la App, se consume alrededor de 50MB en el solo arranque durante 2 segundos. Esto puede ser por el esfuerzo necesario para poner los recursos como iconos, fuentes y demás en la memoria.
2. Hay pequeños picos en cada interacción del usuario, pero no representa ningún consumo alto de memoria. Lo que significa que en este dispositivo la app funciona de forma optima ante los eventos.
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/1408be14-ed95-4e30-8df7-ad516e986fde)


# Desempeño Network
El el siguiente grafico se observa:
1. Hay unos picos mas alto que otros. Lo que concluimos es que corresponde al tamaño de request y response de los servicios ya que hay servicios con menos contenido que otros. 
2. Despise de un segundo llamado los picos son mas bajos, lo que indica la presencia de un caching que evita sacar llamados al exterior.

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/1b8ccb4d-7715-431e-abb9-c55a3c2d0251)

# Video del perfilamiento
