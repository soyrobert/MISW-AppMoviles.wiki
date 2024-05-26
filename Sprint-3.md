# APK
El apk se encuentra en el release del sprint 3
https://github.com/soyrobert/MISW-AppMoviles/releases/tag/release_iteracion3

# Texto de la retrospectiva
A continuación encontrará un documento que resume de forma detallada los puntos más importantes de la retrospectiva de la semana.

📝  [Ver documento.](https://github.com/soyrobert/MISW-AppMoviles/files/15308671/Documento.pdf)

🔢 [Ver Miro](https://miro.com/app/board/uXjVKIGqiFk=/?share_link_id=618831766149)

# Diseño Arquitectonico
## Funcionalidades de la aplicación:

* HU1 Ver catálogo de álbumes (Sprint 1 - ya implementada)
* HU2 Ver información de un álbum (Sprint 1 - ya implementada)
* HU3 Ver el listado de artistas (Sprint 2 - ya implementada)
* HU4 Ver la información de un artista (Sprint 2 - ya implementada)
* HU5 Ver el listado de coleccionistas (Sprint 2 - ya implementada)
* HU6 Ver la información de un coleccionista (Sprint 3 - ya implementada)
* HU7 Crear nuevo álbum (Sprint 3 - ya implementada)
* HU9 Comentar y calificar un álbum  (Sprint 3 - ya implementada)

## Diagrama de Componentes:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/0635f35d-c949-4db8-b31c-d68f5609fa9c)


## Diagrama de Paquetes:
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142275813/f7ee127c-2832-4ea7-96a5-8ce6cae3b326)

## Diagrama de Contexto:
![Diagramas-v5-Contexto drawio](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/ab821b27-4839-49bc-bf30-a144f01702b6)

## Diagrama de Información:
![Diagramas-v5-Clases drawio (1)](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/24b5798e-0e11-4c32-ac10-2bf50fcf925b)

# Pruebas

## Pruebas con Firebase
Pruebas de Reconocimiento Aleatorias: Pruebas Robo
Resultados:
![Screenshot 2024-05-23 at 11 45 41 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/74cc63f7-53b4-4330-b783-1f7d89be56da)

<details>

  <summary>Pixel 5, API Level 30</summary>

* Se ejecutaron 137 acciones generando un gráfico como el siguiente: 
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/45a63481-3880-4341-92d2-a3481fe6207b)
* El CPU no sobrepasa el 26% durante la ejecución lo cual es positivo, el uso más alto de memoria RAM es de 300K
![Screenshot 2024-05-23 at 11 53 10 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/21a849ad-b879-48ce-9d06-241e4af28961)

</details>

<details>

  <summary>OnePlus Nord2 5G, API Level 33</summary>

* Se ejecutaron 129 acciones generando un gráfico como el siguiente: 
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/3a6f2b84-3cd3-41c5-9f23-b3051ab51507)
* El CPU no sobrepasa el 28% durante la ejecución lo cual es positivo, el uso más alto de memoria RAM es de 220K
![Screenshot 2024-05-23 at 11 59 45 PM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/3275c19a-0c6b-4d71-ac72-9600ea286b1c)


</details>

<details>

  <summary>Mate 9, API Level 24</summary>

* En este dispositivo se genera un error al ir a la pantalla de Crear Album, por lo tanto la prueba falla, se reporto el respectivo issue en el proyecto.
* Se ejecutaron 19 acciones generando un gráfico como el siguiente: 
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/2efdc039-a979-44e0-98d7-c14df8c37314)
* El CPU no sobrepasa el 25% durante la ejecución lo cual es positivo, el uso más alto de memoria RAM es de 170k
![Screenshot 2024-05-24 at 12 01 50 AM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/06ed0692-c31a-46c1-a91d-05be202d7efc)


</details>

<details>

  <summary>Galaxy A03s, API Level 33</summary>

* Se ejecutaron 113 acciones generando un gráfico como el siguiente: 
![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/5eebd88c-d395-4888-8857-2b5ab0e46ba1)
* El CPU no sobrepasa el 32% durante la ejecución lo cual es positivo, el uso más alto de memoria RAM es de 180k
![Screenshot 2024-05-24 at 12 05 12 AM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/8ca1e878-3a18-48bb-8412-969ec3f9f6aa)

</details>

## Pruebas Monkey

* Resultados de las pruebas Monkey generando 100 eventos:
* Comando utilizado: `adb shell monkey -p com.miso.appvinilos -v 100`
* Se lograron ejecutar los 100 eventos sin generar ningún error:
![Screenshot 2024-05-24 at 12 39 59 AM](https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/7f792ecd-f92e-46b0-a172-1465475f6971)

# Perfilamiento de desempeño

En cada dispositivo se procedió a hacer el análisis de perfilamiento de desempeño con los siguientes pasos sobre la aplicación:

1. Abrir aplicación
2. Ir a listado albums
3. Entrar al album 1
4. Escribir comentario
5. Devolverse al listado de albums
6. Crear album
7. Ir a listado de artistas
8. Entrar al artista 1 y devolverse a listado artistas
9. Ir a listado coleccionistas y entrar en el coleccionista 3
10. Ir a home

* [Perfilamiento dispositivo 1 - emulador Pixel 8 Pro Android Vanilla Ice Cream](Perfilamiento-dispositivo-1-entregafinal)
* [Perfilamiento dispositivo 2 - Samsung Galaxy A22](Perfilamiento-dispositivo-2-entregafinal)
* [Perfilamiento dispositivo 3 - Pixel 7 Pro](Perfilamiento-dispositivo-3-Pixel-7-Pro-entregafinal)
* [Perfilamiento dispositivo 4 - Pixel 8 Pro API 31](Perfilamiento-dispositivo-4-Pixel-8-Pro-API-31-entregafinal)
* [Perfilamiento dispositivo 5 - Pixel 8 Pro API 31](Perfilamiento-dispositivo-4-Pixel-8-Pro-API-31-entregafinal-jhon)

# Reporte del análisis de accesibilidad de la app Vinilos

## Introducción

El presente reporte tiene como objetivo detallar los aspectos de accesibilidad presentes en la aplicación móvil desarrollada, identificando tanto las características que facilitan el uso para personas con discapacidad como las áreas que requieren mejoras.

## 1. Alcance y Metodología
* Aplicación evaluada: Vinilos
* Versión de la aplicación: v3.0.0 (Sprint3)
* Plataforma: Android
* Lenguaje de programación: Kotlin
* Fecha de evaluación: 25 de mayo de 2024
* Metodología de evaluación: Para las pruebas y análisis de accesibilidad, usamos las siguientes técnicas y herramientas:
  1. Accessibility Scanner para Android.
  2. App de Test de Accesibilidad
  3. Lint a través del inspector de codigo.
  4. TalkBack
  5. Firebase Testlab

## 2. Hallazgos
Despues de realizar las pruebas de distintos tipos, encontramos que la aplicación cuenta con excelentes niveles de accesibilidad para los dispotivios destino donde trabajamos. 
### Fortalezas
1. La app cuanta con buen contraste de color.
2. la navegación es sencilla de acceder.
3. La navegación siempre está accesible.
4. Compatible 100% con lectores de pantalla. Principalmente Talkback.
5. Pasó el scan de accesibilidad. solo mostrando 1 issue por datos repetidos.
6. En Lint de analisis de codigo resultó 100% libre de issues.

### Oportunidades
1. Se deberia probar la app de vinilos en mas dispotivios fisicos. Ya que el equipo solo contó  con 2 dispotivios fisicos Android.
2. Se debería probar la app con personas reales que tengan algun tipo de discapacidad para determinar el nivel de accesibilidad desde el punto de vista de un usuario real.

## Evidencias de las pruebas de accesibilidad


<details>
<summary>Experiencia cuando el dispositivo se queda sin Internet</summary>

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/51b0ffb3-7f9b-48d4-9fef-d182698d0b98)

</details>

<details>
<summary>Lint sin Issues de accesibilidad</summary>

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/256e6378-862b-439b-ab09-0d83e31d6d83)


</details>

<details>
<summary>Resultados de Accesibilidad por parte de Firebase en Galaxy A03s, API Level 33</summary>

<img width="1148" alt="Screenshot 2024-05-25 at 11 00 12 PM" src="https://github.com/soyrobert/MISW-AppMoviles/assets/142242801/9f00b44a-ab2f-43cb-ad81-efc0f76dcaed">

Se muestran 2 issues de accesibilidad:
 1. Es relacionado al contraste de colores del Boton agregar, el cual tiene un contraste bajo ya que el boton se encuentra deshabilitado hasta que los campos para crear el Album sean completados.
 2. Por las pruebas que se realizar al crear los features se dejaron dos albumes con el mismo nombre y genero un error de accesibilidad.


</details>

<details>
<summary>Prueba de accesibilidad con Talkback</summary>

https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/bf9cb315-93c4-421b-b931-3dbf422bf86b

</details>

<details>
<summary>Prueba de accesibilidad con Accesibility Scanner</summary>

<details>

<summary>Resumen</summary>

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/142593813/62acb342-6124-4974-a471-ff4f1c7015c6)

</details>

<details>

<summary>Sugerencias en textos</summary>

Las siguientes sugerencias fueron verificadas y si se muestran los textos.

Unexposed Text
[68,148][517,766]
Possible text detected: Folk
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[563,148][1012,766]
Possible text detected: Salsa
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[68,812][517,1430]
Possible text detected: Classical
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[563,812][1012,1498]
Possible text detected: Salsa
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[68,148][517,766]
Possible text detected: MERCEDES
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[68,148][517,766]
Possible text detected: SOSA
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[563,148][1012,766]
Possible text detected: NO BOUNDARIES
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[68,812][517,1430]
Possible text detected: SONG NAME
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[563,812][1012,1498]
Possible unexposed texts detected, including "Rubén Blades y Seis del Solar".
This item may not expose its content to accessibility services.

Unexposed Text
[68,1544][517,1980]
Possible text detected: DIO
Ensure this item's accessibility label includes its visible text.

Unexposed Text
[563,1544][1012,1980]
Possible text detected: a man and
Ensure this item's accessibility label includes its visible text.


</details>

<details>

<summary>Sugerencias en contraste</summary>

Las siguientes sugerencias fueron verificadas y el contraste no afecta la virilidad del contenido.
El texto sigue siendo legible.
Debemos probar con una persona que tenga problemas visuales.

Text contrast
[107,536][973,958]
Consider increasing this item's text foreground to background contrast ratio.
The item's text contrast ratio is 3.38. This ratio is based on an estimated foreground color of #888888 and an estimated background color of #FAF9FD. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text.

Text contrast
[107,958][222,1003]
Consider increasing this item's text foreground to background contrast ratio.
The item's text contrast ratio is 3.38. This ratio is based on an estimated foreground color of #888888 and an estimated background color of #FAF9FD. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text.

Text contrast
[452,1087][628,1144]
Consider increasing this item's text foreground to background contrast ratio.
The item's text contrast ratio is 2.26. This ratio is based on an estimated foreground color of #949498 and an estimated background color of #DFDEE2. Consider using colors that result in a contrast ratio greater than 4.50 for small text, or 3.00 for large text.
</details>

</details>



## Conclusiones
1. Hacer una app 100% accesible que cubra el 100% del mercado de dispositivos es complejo.
2. Las pruebas de accesibilidad se pueden ver afectadas por factores subjetivos sesgadas por opiniones y gustos.
3. La app de vinilos para ser una app con 8 funcionaldiades principales, cuenta con un excelente nivel de accesibilidad en los dispotivos probados. (mencionados arriba)
4. Es más facil y barato implementar accesibilidad desde el principio del desarrollo de una App que al final.

# Documento de Estrategia y Resultado de Pruebas
[Iteración 3 - Estrategia  y Resultado de pruebas.pdf](https://github.com/soyrobert/MISW-AppMoviles/files/15447874/Iteracion.3.-.Estrategia.y.Resultado.de.pruebas.pdf)

# Micro-optimizaciones realizadas

## Code inspector

Utilizamos el code inspector para eliminar pedazos de códigos que no son necesarios para el funcionamiento de la app pero si pueden tener un costo en el desempeño.

Antes de arreglar:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/b3bcd018-932d-426e-8dbc-a840d15651cb)

Después de arreglar:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/8e298da6-475e-4d75-b9cb-65dbdac39a46)

ya estas últimas sugerencias del code inspector no las encontramos validas dado que al remover los parámetros se daña el funcionamiento de la app. Efectivamente son parámetros que si estamos utilizando en el proceso.

## Implementación de Caché

Una mejora importante que en el desempeño de la app fue la implementación de Caché. Esta mejora la vimos reflejada en el perfilamiento de desempeño de la app en diferentes dispositivos y emuladores. Esta mejora consiste en ajustar el Network Service Adapter de retrofit para que use caché:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/45651d46-8b6b-4f81-b0df-28b7e80c8607)

y en ajustar la forma como construimos la instancia de retrofit para que ajuste el comportamiento dependiendo de si hay o no conexión a internet en el dispositivo:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/369cc16e-b99e-42ab-832b-125232d62a56)


## Implementación de Dispatchers.IO 

Finalmente implementamos Dispatchers.IO en los ViewModel para no bloquear el hilo principal en tareas de obtener datos desde el backend:

![image](https://github.com/soyrobert/MISW-AppMoviles/assets/17055234/6bd18adb-1a11-47b8-80b1-0623aebf6456)
 