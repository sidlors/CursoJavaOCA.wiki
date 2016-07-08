## Temas

* Descripción de la herencia
* Trabajar con superclases y subclases
* Polimorfismo básicas y sobreescritura de métodos
* Interfaces
* El Objeto ***object***

### Concepto de Herencia

La idea de la herencia es permitir la creación de  nuevas clases basadas en clases existentes.

Cuando heredamos de una clase existente, re-usamos  (o heredamos) métodos y campos, y agregamos nuevos campos y métodos para cumplir con la situación nueva.

Cada vez que encontremos la relación "es-un" entre dos clases (semanticamente hablando) estamos ante la presencia de herencia.

La clase ya existente es llamada superclass, o clase base, o clase padre.

La clase nueva es llamada subclase, clase derivada, o clase hija.

A través de la herencia podemos agregar nuevos campos, y podemos agregar o sobre escribir métodos (override). Sobre escribir un método es redefinirlo en la case heredada.

## Jerarquía de Herencia

El ejemplo que nos presenta el material de oracle nos muestra el siguiente modelo


![](https://snag.gy/mQNbcy.jpg)

Analizandolo vemos que el objeto camisa, pantalo y calcetas tiene metodos que se pueden compartir

![](https://snag.gy/IolikV.jpg)

De tal forma que si abstraemos o factorizamos esos elementos comunes en una clase generica llamada *Clothing* nuestro modelo quedaria asi

![](https://snag.gy/mpRqS3.jpg)

Ahora programaticamente esto nos lleva a trabajar con variables (referencias a objertos) que puedan moverse atravez de esta jerarquia establecida de Clases

No olvidemos que el concepto de objeto es una instancia de clase que por tanto existe dinamicamente en un sistema

Nuestro labor como desarroladores es cuidar el principio de buen diseño de software

***Soporte de creacion Dinamica de objetos*** :pray:


## Herencia en Java

### Polimorfismo

En Java una variable X puede usarse para referirse a cualquier objeto de cualquier subclase de la clase X.

Esta es una forma de polimorfismo por que se puede referirse.

### Subclase

La siguiente es la Sintaxis para declarar una subclase

![](https://snag.gy/htGLi1.jpg)

Palabras clave, extends, super y this

![](https://snag.gy/Ak7GqV.jpg)

La palabra reservada extends no permite indicarle al compilador de la jvm que la clase herdara de Clothing

Es importante saber que en JAVA la herencia es simple, es decir solo se puede extender de una sola clase, no confudir con implementar interfaces pues ahi si es posible en JAVA implementar n Interfaces.


### Clases Abstractas (abstract classes)

A veces una super clase tiene sentido como un objeto, y a veces no tiene sentido.

En nuestro caso de estudio, Duke's Choice
modelamos camisas, calcetines y pantalones, pero no tiene ningun sentido crear un elemento individual denomina "Clothing".

Además, en la aplicacion, la ropa superclase puede declarar algunos métodos que pueden ser necesarios en cada subclase (y por lo tanto pueden estar en la superclase), pero en realidad no puede ser implementado en el superclase.

![](https://snag.gy/qsGkOS.jpg)



Es muy importante tener en cuenta el mejor uso de la herencia


* Comprobar la adecuación con el "es una" frase.
  - La frase "una camisa es una prenda de vestir" expresa una válida enlace de la herencia.
  - La frase "un sombrero es un calcetín" expresa un inválido enlace de la herencia.


### Sobreescritura de los métodos de la superclase

Los métodos que existen en la superclase pueden ser:

  * No se ha aplicado en la subclase
    - El método declarado en la superclase se utilizará en tiempo de ejecución.

  * Se implementó en la subclase
     - El método declarado en la subclase se utiliza en tiempo de ejecución.


Las subclases pueden implementar métodos que ya cuentan con implementaciones en la superclase. En esto Caso de las implementaciones del método en la subclase se dice que anula la implementación del método de la superclase.

### Tipos de referencia superclase

Hasta ahora ha visto la clase utilizada como el tipo de referencia para el objeto creado

  * Para utilizar la clase camisa como el tipo de referencia para la camiseta
  objeto: Shirt
```JAVA
   Shirt myShirt = new ();
```
  * Pero también se puede utilizar la superclase como la referencia:

```java
Clothing clothingItem1 = new Shirt();
Clothing clothingItem2 = new Trousers();
```

### Ligado Dinámico

Es importante entender qué método es aplicado al invocar uno a un objeto que se puede referir a instancias de distinta clase.

Tenemos en el ejemplo

![](https://snag.gy/hlpIVm.jpg)

Al momento de la compilación el compilador intenta resolver el método que corresponde según su nombre y parámetro.  

Si la superclase y la clase base tiene definido el mismo método ¿Cuál se llama?. Si el método en la clase declarada para la variable no es privado, static, o final, se invocará en forma dinámica.

Esto es, se invocará el método definido según el objeto referenciado por el nombre y no según la declaración del nombre.  Por ello, si una clase derivada redefine el mismo método, éste será invocado.


### Casting

Cómo podemos acceder a los métodos definido en una clase derivada pero no en la base? Se debe hacer un cambio de tipo forzado.

![](https://snag.gy/QkqHxN.jpg)

Por ejemplo:

  ```java
      Clothing t= new Trousers(..);
  ```

Usando t  no podemos acceder a los métodos sólo presentes en Trousers.

  Si queremos hacerlo, usamos:

  ```java
      Trousers m = (Trousers) e;
  ```


![](https://snag.gy/jCE0Yw.jpg)


Ahora sí podemos invocar todos los métodos de Manager sobre m.  ¿Cómo sabemos que se aloja una instancia de Manager? Lo podemos preguntar con el operador instanceof.

  ```java
      if (e instance of Clothing) {
         m = (Clothing) e;
      .....
      }
  ```

### Superclase Object

Toda clase en Java hereda de la clase Object. Ésta no requiere ser indicada en forma explícita. Esto permite que podamos agrupar en forma genérica elementos de cualquier clase. En esta clase hay métodos como equals() y toString() que en la mayoría de loa casos conviene sobremontar. ver documentación de clase Object.



Programación Genérica (Generic Programming)

Se le llama al hecho que podamos crear código válido para cualquier tipo de dato específico. Por ejemplo en alguna clase podríamos incorporar:


```java
static int find (Object [ ] a , Object key){
    int i;
    for (i=0; i < a.length; i++)
       if (a[i].equals(key) return i;   // encontrado
    return -1;        // no exitoso
}
```
