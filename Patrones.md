##Patrones de Diseño

Cuando empezamos a desarrollar software, es común que cada quien utilice su propia lógica, conocimientos y experiencia para crear código. Y esto muchas veces resulta en desarrollos complejos que sólo su creador entiende. Pero, ¿es posible desarrollar un módulo que otro programador pueda aprovechar entender y mejorar? La respuesta está en los patrones de diseño.

Estos básicamente son  modelos muestra que sirven como guía para que los programadores trabajen sobre ellos. Este es el primero de una serie de artículos en los que te mostraré cómo se usan y cómo pueden ayudarte a crear proyectos colaborativos. Pero primero, veamos algunas definiciones:

###Según Wikipedia 

>Los patrones de diseño son la base para la búsqueda de soluciones a problemas comunes en el desarrollo de software y otros ámbitos referentes al diseño de interacción o interfaces.

Esta es una definición que considero correcta ya que cuando conoces un patrón, puedes ver inmediatamente dónde puede serte útil. En resumen y de forma sencilla, un patrón de diseño es una manera de resolver un problema.

Un patrón de diseño debe cumplir al menos con los siguientes objetivos

* Estandarizar el lenguaje entre programadores
* Evitar perder tiempo en soluciones a problemas ya resueltos o conocidos
* Crear código reusable (excelente ventaja)
* Los patrones de diseño se clasifican en tres tipos diferentes dependiendo del tipo de problema que resuelven. 

Estos pueden ser creacionales, estructurales y de comportamiento.

###Creacionales

Su objetivo es resolver los problemas de creación de instancia. Por ejemplo:

* Singleton (Instancia única): Nos garantiza la existencia de una única instancia para una clase.
* Prototype (prototipo): Clona las instancias ya existentes.

###Estructurales

Su nombre es muy descriptivo, se ocupa de resolver problemas sobre la estructura de las clases. Por ejemplo:

* Bridge (Puente) Separa la abstracción de la implementación.
* Decorator (Decorador) Agrega funcionalidades a una clase de forma dinámica.
* Facade (Fachada) Nos provee una interfaz unificada y simple para acceder a un sistema más complejo.


###Comportamiento

Nos ayuda a resolver problemas relacionados con el comportamiento de la aplicación. Ofrece soluciones respecto a la interacción y responsabilidad entre objetos y clases. Por ejemplo:

* Observer (Observador) La definición que provee Wikipedia es bastante entendible y real, dice “Define una dependencia de uno-a-muchos entre objetos, de forma que cuando un objeto cambie de estado se notifique y actualicen automáticamente todos los objetos que dependen de él.”

Existen muchos patrones, pero lo importante es saber que existen y preocuparnos por entenderlos y usarlos. De esta manera, podrás convertirte en un profesional en el mundo de la programación.

En un mundo ideal, todo programador debería aprender la sintaxis de la programación y luego los patrones de diseño. Estos te servirán como guía para escribir código de la manera correcta y te ayudarán a resolver problemas de una manera estándar y profesional.