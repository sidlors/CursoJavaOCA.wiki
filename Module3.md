_______________________________________________________________

###Etapas del Ciclo de Vida del producto 

![](http://snag.gy/Kk4Xu.jpg)

_______________________________________________________________

###El trabajo de Realizar una solucion de Software

![](http://snag.gy/yslIy.jpg)

_______________________________________________________________

###El analisis de una solución

![](http://snag.gy/icOGm.jpg)

El Dominio del Problema

![](http://snag.gy/nk7St.jpg)

Identificacion de las abstracciones (clases) :+1:

![](http://snag.gy/8PUNT.jpg) 

Identificacion y relaciones de las abstracciones analizadas

![](http://snag.gy/mpbnc.jpg)

Identificacion de Atributos relevantes de las abstracciones analizadas

![](http://snag.gy/a9J5F.jpg)

Documentacion (Modelado Standard)

![](http://snag.gy/da76K.jpg)

Un primer diagrama, El diagrama de Clases

![](http://snag.gy/SLitc.jpg)

##Casos de Uso :memo: 

`Un caso de uso es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso. `

`Los personajes o entidades que participarán en un caso de uso se denominan actores. `

`En el contexto de ingeniería del software, un caso de uso es una secuencia de interacciones que se desarrollarán entre un sistema y sus actores en respuesta a un evento que inicia un actor principal sobre el propio sistema. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. `

`Una relación es una conexión entre los elementos del modelo, por ejemplo la especialización y la generalización son relaciones.`
_______________________________________________________________


#Ciclos

Los ciclos son estructuras de código que nos permiten representar situaciones como “mandar a cada cliente un e-mail con las ofertas del mes” o “mientras haya papas en el cajón, tengo que pelarlas”. 

En Java tenemos cuatro estructuras de ciclos, todas con el mismo poder, pero cada una con una expresividad distinta. Tenemos el ciclo for, el while, el do whiley el for each.

###El ciclo for

El ciclo for (para) es una de las estructuras más usadas en los lenguajes  de programación. Consta de cuatro partes: la inicialización, la condición, el paso siguiente y el cuerpo del ciclo. Veamos cómo se ve esto en Java.

```java
  int sum = 0;
  for(int i = 0; i < 4; i++) {
     sum += i;
  }
```


El fragmento de código anterior suma los números 0, 1, 2 y 3 en la variable sum. La primera línea es la declaración e inicialización de la variable sumen 0. Luego tenemos el ciclo fordonde podemos apreciar la inicialización (int i = 0) dónde declaramos otra variable. Esta variable solo puede ser accedida por el código for. Separada por un punto y 
coma tenemos la condición (i < 4), que dice si la variable ies menor a 4. 

Después, también separado por un punto y coma, encontramos el paso siguiente (i++) que en este caso dice “incrementar en 1 la variable i”

