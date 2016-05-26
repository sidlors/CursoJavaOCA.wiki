#Topics

* • Create a while loop
* • Develop a for loop
* • Nest a for loop and a while loop
* • Use an array in a for loop
* • Code and nest a do/while loop
* • Compare loop constructs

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
