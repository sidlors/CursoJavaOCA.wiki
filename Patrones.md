## Patrones de Diseño - ¿Que es un patron de diseño? - ¿Cuando utilizar los Patrones de Diseño? - ¿Cuando No utilizar los Patrones de Diseño? -Beneficios


Cuando empezamos a desarrollar software, es común que cada quien utilice su propia lógica, conocimientos y experiencia para crear código. Y esto muchas veces resulta en desarrollos complejos que sólo su creador entiende. Pero, ¿es posible desarrollar un módulo que otro programador pueda aprovechar entender y mejorar? La respuesta está en los patrones de diseño.

Estos básicamente son  modelos muestra que sirven como guía para que los programadores trabajen sobre ellos. Este es el primero de una serie de artículos en los que te mostraré cómo se usan y cómo pueden ayudarte a crear proyectos colaborativos. Pero primero, veamos algunas definiciones:

### El concepto de Patrones de Diseño

>"Un patrón describe un problema el cual ocurre una y otra vez en nuestro ambiente, y además describe el núcleo de la solución a tal problema, de una manera tal que puedes usar esta solución millones de veces, sin hacer lo mismo dos veces." [Christopher Alexander]

Aunque Alexander se refería a patrones en ciudades y edificios, lo que dice también es  válido para patrones de diseño orientados a objetos.

Los patrones de diseño tratan los problemas del diseño del software que se repiten y que se presentan en situaciones particulares con el fin de proponer soluciones a ella. Son soluciones exitosas a problemas comunes.

Estas soluciones han ido evolucionando a través del tiempo. Existen muchas formas de implementar patrones de diseño. Los detalles de las implementaciones se llaman estrategias.

**En resumen, son soluciones simples y elegantes a problemas específicos del diseño de software orientado a objetos.**

### ¿Cuando utilizar los Patrones de Diseño?

Como analistas y programadores vamos desarrollando a diario nuestras habilidades de resolver problemas usuales que se presentan en el desarrollo del software. Por cada problema que se nos presenta pensamos diferentes formas de resolverlo, incluyendo soluciones exitosas que ya hemos usado anteriormente en problemas similares.

Antes de comenzar nuestro diseño, deberíamos realizar un estudio meticuloso del problema en el que nos encontramos y explorarlo en busca de patrones que hayan sido utilizados previamente con éxito. Estos patrones nos ayudaran a que nuestro proyecto evolucione mucho mas rápido.

### ¿Cuando NO utilizar los Patrones de Diseño?

Si hay una sensación que describa lo que puede sentir  un desarrollador o diseñador después de conocer los patrones de diseño esa podría ser la euforia. Esta euforia viene producida por haber encontrado un mecanismo que convierte lo que era era una labor artesana y tediosa, en un proceso solido y basado en estándares, mundialmente conocido y con probado éxito.

Después de recién iniciarse en los patrones, probablemente el paso siguiente que debemos tomar sera emprender el rediseño de algún proyecto aun vigente y intentar aplicar todas las maravillosas técnicas que se han aprendido para que así estos proyectos se aprovechen de todos los beneficios inherentes al uso de patrones de diseño.

Esto termina en intentar que se aplique estos patrones en toda situación donde sea posible, aun en aquellas donde no deba aplicarse.

### Beneficios

Establecen un leguaje entre desarrolladores comun, ya que la hacer referencia a uno de estos patrones que comentaremos cualquier desarrollador sabe el concepto, ademas de que formaliza un vocabulario común entre diseñadores.

Proporcionan elementos reusables en el diseño de sistemas de software, lo que significa que es aplicable a diferentes problemas de diseño en distintas circunstancias.

Efectividad comprobada en la resolución de problemas similares en ocaciones anteriores.

Estandarizan el diseño, lo que beneficia notablemente a los desarrolladores.


Facilitan el aprendizaje de las nuevas generaciones de diseñadores y desarrolladores utilizando conocimientos ya existentes.

Estos pueden ser creacionales, estructurales y de comportamiento.


## Clasificación según su propósito.


Esta clasificación a su vez se puede subdividir en 3 grupos importantes.

![](https://camo.githubusercontent.com/897917cac6896c56b50e441094fe851f04809529/687474703a2f2f7777772e676f667061747465726e732e636f6d2f696d616765732f676f665061747465726e732e6a7067)

### Creacionales

Definen la mejor manera en que  un objeto es instanciado. El objetivo de estos patrones es de abstraer el proceso de instanciación y ocultar los detalles de como los objetos son creados o inicializados.

Los patrones creacionales son:

[Factory Method](https://github.com/sidlors/patrones/tree/master/05.1_FactoryMethod)

[Abstract Factory](https://github.com/sidlors/patrones/tree/master/05_AbstractFactory)

[Builder](https://github.com/sidlors/patrones/tree/master/04_Builder)

[Prototype](https://github.com/sidlors/patrones/tree/master/06_Prototype)

[Singleton](https://github.com/sidlors/patrones/tree/master/02_Singleton)

### Comportamiento

Permiten definir la comunicación entre los objetos del sistema y el flujo de la información entre los mismos.

Los patrones de comportamiento son:

[Interpreter]()

[Template Method](https://github.com/sidlors/patrones/tree/master/18_MetodoPlantilla)

[Chain of responsability](https://github.com/sidlors/patrones/tree/master/14_Cadena)

[Command]()

[Iterator](https://github.com/sidlors/patrones/tree/master/19_Iterador)

[Mediator]()

[Memento](https://github.com/sidlors/patrones/tree/master/17_Memento)

[Observer](https://github.com/sidlors/patrones/tree/master/13_Observador)

[State](https://github.com/sidlors/patrones/tree/master/15_Estado)

[Strategy](https://github.com/sidlors/patrones/tree/master/16_Estrategia)

[Visitor]()

### Estructurales

Permiten crear grupos de objetos para ayudarnos a realizar tareas complejas.

Los patrones de estructurales son:

[Adapter](https://github.com/sidlors/patrones/tree/master/08_Adaptador)

[Bridge](https://github.com/sidlors/patrones/tree/master/10_Puente)

[Composite](https://github.com/sidlors/patrones/tree/master/11_Compuesto)

[Decorator](https://github.com/sidlors/patrones/tree/master/12_Decorador)

[Facade](https://github.com/sidlors/patrones/tree/master/09_Fachada)

[Flyweight]()

[Proxy](https://github.com/sidlors/patrones/tree/master/07_Proxy)



## Clasificación según alcance

### De clase

Son basados en la herencia de clases.

Interpreter
Template Method.
Adapter.
Factory Method.

### De objeto

Se basan en la utilización dinámica de objetos.
Chain of responsability.


Command.
Iterator.
Mediator.
Memento.
Observer.
State.
Strategy.
Visitor.
Abstract Factory.
Builder.
Prototype.
Singleton.
Adapter.
Bridge.
Composite.
Decorator.
Facade.
Flyweight.
Proxy.


En total son 23 patrones cada uno diferente del otro (aunque hay patrones muy parecidos.) es recomendable conocerlos y luego ir aplicándolos muy de a poco.

# Conclusion

En un mundo ideal, todo programador debería aprender la sintaxis de la programación y luego los patrones de diseño. Estos te servirán como guía para escribir código de la manera correcta y te ayudarán a resolver problemas de una manera estándar y profesional.
