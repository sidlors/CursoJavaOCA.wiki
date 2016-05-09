
#Codificacion de la solución en Java



###Tipos de Datos En Java

Como ejemplo podemos definir una variable a que contenga 32 y esto lo escribimos como a = 32. 

Posteriormente podemos cambiar el valor de **a**y hacer **a = 78**. 

O hacer “a” equivalente al valor de otra variable “b” así:

 **a = b**.

Dado que antes hemos dicho que un objeto también ocupa un espacio de memoria: ¿en qué se parecen y en qué se diferencia un objeto de una variable? Consideraremos que las variables son entidades elementales: un número, un carácter, un valor verdadero o falso… mientras que los objetos son entidades complejas que pueden estar formadas por la agrupación de muchas variables y métodos. Pero ambas cosas ocupan lo mismo: un espacio de memoria (que puede ser más o menos grande).

En los programas en Java puede ser necesario tanto el uso de datos elementales como de datos complejos. Por eso en Java se usa el término “Tipos de datos” para englobar a cualquier cosa que ocupa un espacio de memoria y que puede ir tomando distintos valores o características durante la ejecución del programa. 

Es decir, en vez de hablar de tipos de variables o de tipos de objetos, hablaremos simplemente de tipos de datos. Sin embargo, a veces “coloquialmente” no se utiliza la terminología de forma estricta: puedes encontrarte textos o páginas web donde se habla de una variable en alusión a un objeto.

En Java diferenciamos dos tipos de datos: por un lado, los tipos primitivos, que se corresponden con los tipos de variables en lenguajes como C y que son los datos elementales que hemos citado. Por otro lado, los tipos objeto (que normalmente incluyen métodos).

Veamos los tipos de datos en Java sobre un esquema de síntesis:


![](http://images4.hiboox.com/images/4511/2faeb89d82ab95913cc7fa504247e095.jpg)


###Metodos y Encapsulacion
###Control de Flujo



###Palabras reservadas 

Java define una serie de palabras para la identificación de operaciones, métodos, clases etc con el fin de que el compilador pueda entender los procesos que se están desarrollando... estas palabras no pueden ser usadas por el desarrollador para nombres de métodos, variables, clases entre otras, pues como se mencionó cada una tiene un objetivo dentro del lenguaje ([Su uso aqui](ApendiceB))

![](http://3.bp.blogspot.com/-zXl8JvxjXDk/U1Kb-i-cvlI/AAAAAAAACxQ/91EUaMWb8bg/s1600/palabras+reservadas.jpg)

##Convensión de codificación en JAVA

Existe [convensiones de codificacion de Java](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html) que todo programador java debe conocer mínimamente


###Convenciones Clases e Interfaces.

La primer letra debe ser mayúscula Utiliza nomenclatura nombreClase

Para las clases, los nombres deben de ser sustantivos (Sujeto) y van después de la palabra reservada class
Para las interfaces, los nombres deben de ser adjetivos (Califica el sustantivo) y van después de la palabra reservada interface

Ej: 
```java
class Persona{}
...
class  ClasePrincipal{}
...
class  VentanaRegistro{}
...
interface ActionListener{}
...
interface MouseInputListener{}
```

###Convenciones en Paquetes.

Los paquetes deben ser escritos todo en minúscula. 
Van después de la palabra reservada package 
Si se van a usar paquetes dentro de otros paquetes, se unen mediante un punto (.)  y finalizan con ;

Ej:  
```java
package ventanas;
package vo;
package dao; 
package imagenes.iconos;
```
_______________________________________________________________

###Convenciones en Métodos.

En los métodos La primer letra debe ser minúscula Utiliza nomenclatura nombreMetodo
Los nombres deben conformarse por el par verbo + sustantivo
el nombre va después del tipo de método (void, int, double, String)
al finalizar el nombre del método debe indicarse mediante paréntesis con o sin argumentos ()

Ej:  
```java
void miMetodo(){
 ...
}
int sumaEnteros(int a, int b){
 ...
}
Sting mensaje(String saludo){
 ...
}
boolean retornaPermisos(int tipoUsuario){
 ...
}
```

###Convenciones en Variables.

Las variables  La primer letra debe ser minúscula Utiliza nomenclatura nombreVariable
el nombre va después del tipo de dato (int, String, double, boolean) Es recomendable utilizar nombres con un significado explícito, y en lo posible, cortos

Ej:  
```java
int edad;
String nombre;
String direccionResidencia;
boolean resultadoPrueba;
```

###Convenciones en Constantes.

En las constantes todas las letras de cada palabra deben estar en mayúsculas
Se separa cada palabra con un _
se declaran similar a las variables, con la diferencia de que el tipo de dato va después de la palabra reservada final.

Ej:  

```java
final int EDAD;
final String CODIGO_CIUDAD;
final double PI;
```

###Archivo de Codigo Fuente de Java

Estructurar Clases


* La declaración de la clase 
* Declaraciones e inicialización de los atributos de la variable (opcional) 
* Métodos (opcional) 
* Comentarios (opcional) 

![](http://snag.gy/oj4at.jpg)


##Reglas de codificacion de un archivo fuente .java que se deben aprender :eyes: 


* Si la clase esta en un paquete particular, la sentencia *package* debe ser la primera línea de "código" (ya que puede tener comentarios antes) en el archivo fuente. 
* Si se declaran de importación (*import*), que deben venir después de la sentencia de package (o al comienzo del archivo si no existe una sentencia de paquete) y debe venir antes de la declaración de la clase. 
* Paquete de declaraciones de importación y se aplicarán a todas las clases en el archivo de origen, si te gusta o no. 
* Un archivo fuente sólo puede tener una sentencia de package, pero puede tener tantas imports como sea necesario. 
* Un código fuente sólo puede tener una clase pública. 
* Un archivo puede tener más de una clase que no es pública; por ejemplo, se puede declarar las clases internas privadas, esto podría ser útil si tiene un POJO que se utiliza exclusivamente en su clase. 
* Si el archivo de fuente contiene una clase pública, el nombre del archivo de fuente debe coincidir (en mi ejemplo anterior, ya que tengo una clase pública denominada MonkeySniffer, el archivo de origen debe ser nombrado MonkeySniffer.java). 
* Si el archivo de fuente no tiene una clase pública, es decir, que sólo cuenta con clases particulares, entonces no hay restricciones de nomenclatura en el archivo de origen.


###Ejemplo
```java
// You can make comments before the package statement if you wish
package com.jameselsey.zoo;
 
/*
    Import statements (if there are any) must come after the package
    and before the class declaration.
 */
import java.util.ArrayList;
import java.util.List;
 
public class MonkeySniffer
{
    public static void main(String[] args)
    {
        List<String> myList = new ArrayList<String>();
        myList.add("Gibbon");
        System.out.println("I smell a " + myList.get(0));
 
        MonkeyInners monkeyInners = new MonkeyInners();
        System.out.println(monkeyInners.inners);
    }
}
 
class MonkeyInners
{
    String inners = "This is an inner!";
}
```

_______________________________________________________________

##Entorno de Desarrollo Integrado (IDE).

Un entorno de desarrollo integrado, es un entorno de programación que ha sido empaquetado como un programa de aplicación, es decir, consiste al menos de un editor de código, un compilador, un depurador y un constructor de interfaz gráfica (GUI).

Los IDE proveen un marco de trabajo amigable para la mayoría de los lenguajes de programación tales como C++, PHP, Python, Java, C#, Delphi, Visual Basic, etc. En algunos lenguajes, un IDE puede funcionar como un sistema en tiempo de ejecución, en donde se permite utilizar el lenguaje de programación en forma interactiva, sin necesidad de trabajo orientado a archivos de texto.

Algunos ejemplos de entornos integrados de desarrollo (IDE) son los siguientes:

* Eclipse
* NetBeans
* IntelliJ IDEA
* JBuilder de Borland
* JDeveloper de Oracle

