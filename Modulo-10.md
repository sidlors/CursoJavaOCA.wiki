###Topics

* Creating and invoking methods
* Static methods and variables
* Method overloading

###Creacion e invocacion de metodos

sintaxis
```
[modifiers] return_type method_identifier ([arguments]) {
     method_code_block
}
```

![](https://snag.gy/UJb5mY.jpg)

![](https://snag.gy/kXKP2z.jpg)

![](https://snag.gy/N3bYPB.jpg)

![](https://snag.gy/kC7Sor.jpg)

###Invoking a Method in the Same Class

```java
public class Elevator {
   public boolean doorOpen=false;
   public int currentFloor = 1;
   public final int TOP_FLOOR = 5;
   public final int BOTTOM_FLOOR = 1;
   public void openDoor() {
   // Check if door already open
   if ( !checkDoorStatus() ) {
      // door opening code
   }
}
```

###Invocación de un método en una clase diferente

![](https://snag.gy/BV6qZA.jpg)

###Ventajas del Método de Uso métodos:

* Adaptar los programas más legible y fácil de mantener
* Hacer el desarrollo y mantenimiento más rápido
* Son fundamentales para el software reutilizable
* Permitir que los objetos separados para comunicarse y para distribuir el trabajo realizado por el programa

###Metodos y variables estaticas

![](https://snag.gy/tNqyTO.jpg)

###API

![](https://snag.gy/3rAwjH.jpg)

###Crear variables y metodos estaticos

Métodos y las **variables no locales** pueden ser estáticos.

* Es decir pertenecen a la clase y no el objeto.
* Se declaran usando la palabra clave _static_:
    static Properties getProperties()
* La invocación de métodos estáticos:
    Classname.method ();
* Acceso a variables estáticas en otra clase: Classname.attribute_name;
* Acceso a variables estáticas en la misma clase: nombre_atributo;

Ejemplo 

```java
public static char convertShirtSize(int numericalSize) {
  if (numericalSize < 10) {
    return 'S';
  }else if (numericalSize < 14) {
    return 'M';
  }else if (numericalSize < 18) {
    return 'L';
  }else {
    return 'X';
  }
}
```

![](https://snag.gy/YWuz5Q.jpg)

###Metodos y variables estaticas en el API de java

![](https://snag.gy/Dqokap.jpg)

##Sobre carga de metodos

Reglas de la sobrecarga de métodos sobrecargados:

* Tienen el mismo nombre
* Tener diferentes firmas
  - Número diferente y / o de diferente tipo y / u orden diferente de parámetros
* Puede tener una funcionalidad diferente o una funcionalidad similar
* Ampliamente utilizado en las clases de cimentación

```java
public final class Calculator {
  public static int sum(int numberOne, int numberTwo){
    System.out.println("Method One");
    return numberOne + numberTwo;
  }
  public static float sum(float numberOne, float numberTwo) {
    System.out.println("Method Two");
    return numberOne + numberTwo;
  }
  public static float sum(int numberOne, float numberTwo) {
    System.out.println("Method Three");
    return numberOne + numberTwo;
  }
}
```

###Uso de metodos sobrecargados

```java
public class CalculatorTest {
   public static void main(String [] args) {
     int totalOne = Calculator.sum(2,3);
     System.out.println("The total is " + totalOne);
     float totalTwo = Calculator.sum(15.99F, 12.85F);
     System.out.println(totalTwo);
     float totalThree = Calculator.sum(2, 12.85F);
     System.out.println(totalThree);
   }
}
```

![](https://snag.gy/IDBe1h.jpg)