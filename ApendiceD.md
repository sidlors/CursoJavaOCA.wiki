[UML Presentacion](https://prezi.com/r2meic3oiddw/copy-of-diagrama-de-clases/)

Realizar el diagramas de clase de la practica 4

[Guia Rapida de UML](https://dzone.com/storage/assets/3980-rc112-010d-uml.pdf)


[Libro en Español](https://drive.google.com/open?id=0B1ZDulbxrdz6MGQtbnBlNFB4TTA)

Te recomiendo usar

https://www.gliffy.com/


[UML Material Oficial](https://drive.google.com/file/d/0B1ZDulbxrdz6YVQxYzloeVR2RUk/view?usp=sharing)

[UML Oficial 2](https://drive.google.com/file/d/0B1ZDulbxrdz6X2NOd0M3VHdSbVU/view?usp=sharing)



Clases.

La representación en UML de una clase es un rectángulo dividido en tres partes de forma vertical.

La primer parte de arriba hacia abajo muestra el nombre de la clase.
La parte de en medio muestra los atributos (variables) de la clase.
La parte final del rectángulo muestra los métodos (comportamiento) de la clase.

![](http://mentoringit.com.mx/uploads/tutorial/35/9af216e1d789db7e0e7872abe87dd6ab.png)

clase JAVA

Según nuestro diagrama de clase se puede obtener la siguiente descripción:

Nombre de la clase: Vehiculo.
Atributos de la clase: velocidadMaxima, y velocidadMinima ambos de tipo float.
Métodos de la clase: encender() y apagar(), ambos métodos indican que cualquier Vehiculo se puede encender o apagar, ninguno de los métodos recibe parámetros y tampoco retorna ningún tipo de dato.

Tipos de relación entre clases.

Herencia:es un concepto de programación orientada objetos el cual indica la capacidad de una clase para heredar funcionalidad de otra clase (superclase) y además agregar funcionalidad propia. En UML la herencia se representa con una línea la cual tiene en uno de los lados un triángulo, el triángulo debe apuntar hacia la superclase.

![](http://mentoringit.com.mx/uploads/tutorial/35/52cb5bb0df9b393280505fd3170038bd.png)



diagrama de clases

Según nuestro diagrama de herencia de clases se puede obtener la siguiente descripción.

Superclase: Vehiculo, todos los vehículos tienen una velocidad máxima y una velocidad mínima y todos los vehículos se pueden encender o apagar (hablando de vehículos motorizados).

Clases hijas: Avion y Submarino ambos son vehículos es decir ambos tienen una velocidad máxima y una velocidad mínima y ambos se pueden encender o apagar, estas características y comportamientos son heredados de la superclase Vehiculo.

La clase Avion agrega funcionalidad y características adicionales como altura máxima y altura mínima, además un avión puede realizar las acciones de despegar, aterrizar y disminuir altura las cuales son propias de un Avion y no de cualquier Vehiculo a diferencia de un Submarino que por ejemplo no despega ni aterriza sino más bien tiene la capacidad de sumergirse y de soportar ciertos metros de profundidad.

La idea del diagrama que representa la herencia de clases es distinguir como dos clases que representan un cierto tipo de Vehiculo pueden heredar las características y comportamientos comunes de un Vehiculo, pero además cada clase es capaz de agregar funcionalidad y características propias.

Agregación: en programación orientada a objetos la agregación indica que un objeto A puede contener referencia de otro objeto B, si el objeto A desaparece el objeto B puede seguir existiendo, la creación del objeto B no es responsabilidad del objeto A, se representa por una línea con la figura de un diamante vacío.

La agregación es considerada como una relación débil entre clases, es decir pueden existir de forma independiente una de la otra.

Por ejemplo nuestro Vehículo puede contener una referencia a un Motor, pero no es obligatorio ya que  podríamos tener un Vehículo sin Motor. El Motor es parte del Vehiculo pero puede existir sin que el Vehiculo exista

![](http://mentoringit.com.mx/uploads/tutorial/35/3ff53433e03b660e0807102f880917a1.png)

Composición: composición se refiere a una relación que puede existir entre dos clases, en la composición si el objeto A contiene una referencia del objeto B y el objeto A desaparece por consecuencia el objeto B también desaparece, se representa por una línea con la figura de un diamante con fondo negro.

La composición es considerada como una relación fuerte entre ambas clases es decir no pueden existir de forma independiente.

Por ejemplo podemos tener un Submarino  el cual tiene una Escotilla, si el Submarino desaparece la Escotilla también, ya que la Escotilla sin el Submarino no tiene ningún uso ni sentido, no puede funcionar por si sola.

![](http://mentoringit.com.mx/uploads/tutorial/35/6e3965ea096dcf7466d34d34940ac762.png)

