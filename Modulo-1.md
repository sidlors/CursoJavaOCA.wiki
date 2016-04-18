#JAVA

##El path Que plantea Oracle Java

![](http://snag.gy/0mHAi)


##Caracteristicas de JAVA

Cuál es la definición para las siguientes palabras:
	
1.	Orientado al objeto 
2.	Distribuido 
3.	Simple
4.	Multihilvanado. 
6.	Plataforma-independiente


Utilizar la Plataforma de Java, componentes de la edición estándar SDK

* 	Entorno de ejecución Java (JRE):  
* 	Máquina virtual de Java (JVM™) para la plataforma que  usted elija 
* 	Bibliotecas de  clase Java para la plataforma que usted elija 
* 	Compilador de Tecnología  Java 
* 	Documentación de la biblioteca de clases Java (API) (como descarga separada) 
* 	Utilidades adicionales, tales como utilidades para crear los ficheros de archivo Java (JAR files) y para reparar programas de Tecnología Java 
* 	Ejemplos de programas de Tecnología Java 


###Etapas del Ciclo de Vida del producto 

![](http://snag.gy/Kk4Xu.jpg)


###El trabajo de Realizar una solucion de Software

![](http://snag.gy/yslIy.jpg)


El analisis de una solución

![](http://snag.gy/icOGm.jpg)

El Dominio del Problema


![](http://snag.gy/nk7St.jpg)

Identificacion de las abstracciones (clases) :+1:

![](http://snag.gy/8PUNT.jpg) 

Identificacion y relaciones de las abstracciones analizadas

![](http://snag.gy/mpbnc.jpg)

Identificacion de Atributos relevantes de las abstracciones analizadas

!()[http://snag.gy/a9J5F.jpg]

Documentacion (Modelado Standard)

![](http://snag.gy/da76K.jpg)

Un primer diagrama, El diagrama de Clases

![](http://snag.gy/SLitc.jpg)

##Casos de Uso :memo: 

`Un caso de uso es una descripción de los pasos o las actividades que deberán realizarse para llevar a cabo algún proceso. `

`Los personajes o entidades que participarán en un caso de uso se denominan actores. `

`En el contexto de ingeniería del software, un caso de uso es una secuencia de interacciones que se desarrollarán entre un sistema y sus actores en respuesta a un evento que inicia un actor principal sobre el propio sistema. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. `

`Una relación es una conexión entre los elementos del modelo, por ejemplo la especialización y la generalización son relaciones.`

###Codificando La solución


Estructurar Clases


* La declaración de la clase 
* Declaraciones e inicialización de los atributos de la variable (opcional) 
* Métodos (opcional) 
* Comentarios (opcional) 

![](http://snag.gy/oj4at.jpg)


##Reglas de codificacion de un archivo fuente .java que se deben aprender :eyes: 

* If you have a package statement, it must be the first “code” line in the source file (you can have comments above it though).
* If you have any import statements, they must come after the package statement (or at the start of the file if there is no package statement) and must come before the class declaration.
* Package and import statements will apply to all classes in the source file, whether you like it or not.
* A source file can only have one package statement, but you can have as many imports as you require.
* A source code can only have one public class.
* A file can have more than one non-public class; for example you can declare private inner classes, this might be useful if you have a POJO that is exclusively used in your class.
* If the source file contains a public class, the name of the source file must match (in my example above, since I have a public class called MonkeySniffer, the source file must be named MonkeySniffer.java).
* If your source file doesn’t have a public class, i.e., it has only private classes, then there are no naming restrictions on the source file.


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