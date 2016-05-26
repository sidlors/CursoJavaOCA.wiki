###Temas

* Declarar, instanciar e inicializar objectos
* Trabajar con referencias a objetos
* Uso de String class
* Uso de Java API documentation
* Uso de StringBuilder class

![](https://snag.gy/xtB90o.jpg)

Ejemplo:

```java
public class Shirt {
  public int shirtID = 0; // Default ID for the shirt
  public String description ="-description required-"; // default
  // The color codes are R=Red, B=Blue, G=Green, U=Unset
  public char colorCode = 'U';
  public double price = 0.0; // Default price all items

  // This method displays the details for an item
  public void display() {
    System.out.println("Item ID: " + shirtID);
    System.out.println("Item description:" +description);
    System.out.println("Color Code: " + colorCode);
    System.out.println("Item price: " + price);
  } // end of display method
} // end of class
```

###Instanciacion de un Objeto

![](https://snag.gy/IorbSU.jpg)

Hay tres pasos para obtener una referencia de objeto:

1. Declarar la referencia.
2. instancia del objeto.
3. Asignar el objeto de la referencia.

Tenga en cuenta que, como se indica en la diapositiva, la forma en que el operador de asignación (= un símbolo) trabaja requiere que la referencia y el objeto de nueva creación deben estar en el mismo objeto.

(Las declaraciones se terminaron con el símbolo de punto y coma y no son las mismas que las líneas. El final de una línea no significa nada para el compilador de Java; sólo ayuda a que el código sea más legible.)


📝 
>El operador de asignación para la asignación de objetos a las referencias es exactamente la misma que la
>operador de asignación para asignar valores simples. No se debe confundir con el símbolo == (igualdad).
>Usted aprenderá más adelante lo que el símbolo de la igualdad se utiliza en Java.

