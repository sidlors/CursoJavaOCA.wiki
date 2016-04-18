#Palabras Reservadas de JAVA

Las palabras claves o reservadas son palabras que Java no permite que los programadores utilicen libremente en cualquier parte del código (por ejemplo, los nombres de variables), sino que tienen un propósito determinado y un contexto específico. Eclipse nos indicará que una palabra está reservada porque estará resaltada con un color 
distinto del texto normal. A continuación encontraremos el listado de palabras claves, su explicación y uso:

* **abstract**: se utiliza en clases y métodos para indicar que son abstractos. Debemos tener en cuenta que en las clases esto significa que sirven para formar una jerarquía y no pueden tener instancias. En los métodos sirve para indicar que la jerarquía que tiene responde al mensaje, pero no define código alguno.
* **assert**: se utiliza para enunciar condiciones que se deben cumplir durante la ejecución. No confundir con las aserciones de JUnit.
*** boolean**: se encarga de representar al tipo primitivo booleano. Las variables de este tipo no son objetos y los únicos valores que pueden tomar son true(verdadero) y false(falso).
* **break**: es una etiqueta que se utiliza para salir de la ejecución de los ciclos (for, while, do while) y de las estructuras switch(ambas las veremos en detalle más adelante).
* **byte**: representa el tipo primitivo de números de 8 bits, entre -128 y 127. Lo valores de este tipo no son objetos.
* **case**: etiqueta usada en las estructuras switchpara indicar un caso.
* **catch**: se utiliza en conjunto con la etiqueta trypara indicar que se espera una excepción (las veremos más adelante) en el código envuelto en la estructura del try.
* **char**: se encarga de representar el tipo primitivo de los caracteres.
* Las variables que corresponden a este tipo no son objetos y de esta forma pueden contener cualquier carácter Unicode.
* **class**: define el comienzo de la declaración de una clase.
* **continue**: al igual que el break, es un etiqueta que se utiliza en los ciclos y sirve para hacer que se interrumpa la ejecución del código de la iteración actual del ciclo y que continúe con la siguiente.
* **default**: puede ser utilizada para definir una la acción por defecto en las estructuras switch.
* **do**: debemos tener en cuenta que se utiliza en combinación con el while para formar la estructura de ciclo do while.
* **double**: representa el tipo primitivo de los números de punto flotante de doble precisión (64 bits) definidos en el estándar IEEE 754.
* **else**: se encarga de representar el camino alternativo en una toma de decisión, se utiliza en conjunto con el llamado if.
* **enum**: nos permite declarar un tipo enumerado, clases que tienen un número fijo y definido de instancias nombradas.
* **extends**: se utiliza para indicar que una clase hereda de otra. Si no se utiliza, por defecto toda clase hereda de la clase Object. También se utiliza para declarar que una interfaz extiende otra (herencia entre interfaces).
* **final**: es un modificador que puede aplicar a clases, métodos variables y argumentos, y puede tener un significado distinto en cada caso. En las clases significa que se puede extender heredando. En caso de los métodos, que las subclases de la clase que lo contiene no pueden redefinirlo. En las variables (tanto las de instancia como las de clase, así como en las definidas en el cuerpo de los métodos) significa que se puede asignar valor sólo una vez. Finalmente, en el caso de los argumentos de los métodos, quiere decir que esa variable no se puede escribir (reasignarle un valor nuevo).
* **finally**: recordemos que se se usa en conjunto con la estructura try, y se encarga de especificar un bloque de código que se ejecuta, sí o sí, al finalizar la ejecución del bloque try.
* **float**: representa al tipo primitivo de los números de punto flotante de simple precisión (32 bits) definidos en el estándar IEEE 754.
* **for**: es la etiqueta que define a la estructura de ciclo más usada.
* **if**: especifica una bifurcación en la ejecución del código guiada por una condición. Si la condición en verdadera (true) entonces se ejecuta el cuerpo del if, si no se lo saltea.
* **implements**: se trata de la manera de indicar que una clase implementa (hereda) de una o varias interfaces. La clase  está obligada a implementar los métodos definidos por las interfaces  que utiliza (a menos que sea una clase abstracta, en cuyo caso las encargadas serán las subclases que corresponden). 
* **import**: declara el uso (importación) de clases y paquetes en un código fuente. Mediante el agregado del modificador static, también se pueden importar métodos estáticosde una clase.
* **instanceof**: instrucción que sirve para preguntar si un objeto es instancia de una determinada clase (o superclase) o interfaz. El resultado que se presenta es el valor trueo false.
* **int**: representa el tipo primitivo de números de 32 bits, entre -2147483648 y 2147483647. Lo valores de este tipo no son objetos.
* **interface**: especifica el comienzo de la definición de una interfaz.
* **long**: se encarga de representar el tipo primitivo de números de 64 bits, se encuentran entre -9223372036854775808 y 9223372036854775807. Lo valores de este tipo no son objetos.
* **native**: modificador de método que indica que este no está implementado en Java sino en otro lenguaje, generalmente en C++.Se utiliza para hacer que Java se comunique con el exterior de la máquina virtual (por ejemplo, para acceder al sistema de archivos o a la red).
* **new**: es el operador de creación de instancias. Se utiliza junto con el nombre de la clase no abstracta que se quiere incluir en la creación de la instancia y los parámetros necesarios para la inicialización de esta. Como resultado se obtiene una nueva instancia de la clase.