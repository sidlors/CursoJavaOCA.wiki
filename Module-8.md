##Topics

* Overview of arrays
* Declaring, instantiating, and initializing arrays
* Accessing command-line arguments
* Working with two-dimensional arrays
* Working with ArrayList

_____________

### Introducción a los Arrays

*  Un Arrays es un objeto contenedor que contiene un grupo de valores de un solo tipo.
*  El tipo de los valores de la matriz puede ser una primitiva o un tipo de objeto.
*  Se establece la longitud de una matriz cuando la matriz es creado.
*  Después de la creación, la longitud de una matriz es fija.
*  Cada elemento de una matriz se llama un elemento.
*  Cada elemento se accede por un índice numérico.
*  El índice del primer elemento es 0 (cero).

![](https://snag.gy/fbNzSI.jpg)

![](https://snag.gy/MazGk9.jpg)

![](https://snag.gy/20pb6C.jpg)

![](https://snag.gy/dZ9LlU.jpg)

![](https://snag.gy/KblsOv.jpg)

________________
![](https://snag.gy/301FRs.jpg)

* Cuando se pasa strings por línea de comandos. Para utilizar estas cadenas, se acceder a ellos atravez de la variable args y opcionalmente convertir su tipo a uno adecuado (porque args es un array de String).

* La clase ArgsTest se muestra en la imagen extrae dos argumentos de cadena transferidos en el comando línea y los muestra.

* Para agregar parámetros en la línea de comandos, debe salir de uno o más espacios después de la clase nombre (en este caso, ArgsTest) y uno o más espacios entre cada parámetro añaden.

![](https://snag.gy/pAaYLx.jpg)


###La clase ArrayList

Los Arrays no son la única manera de almacenar listas de datos relacionados:

* ArrayList es uno de un número de clases de lista.
* Dispone de un conjunto de métodos útiles para la gestión de sus elementos:
  - Add (), get (), remove (), indexOf () y muchos otros
* No es necesario especificar un tamaño cuando se instancia un ArrayList:
  - A medida que agrega más elementos, el ArrayList crecerá a medida necesario.
  - Puede especificar una capacidad inicial, pero no es obligatorio hacerlo.
* Es capaz de almacenar sólo los objetos, no primitivos.
