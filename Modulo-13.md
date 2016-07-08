### Temas

* Manejo de errores: una visión general
* Propagación de Excepciones
* Atrapar y lanzar excepciones
* Múltiples Excepciones y errores

![](https://snag.gy/AOaPNd.jpg)

### ¿Cómo se producen excepciones?

La ejecución del programa normal:

1. Método de llamada llama al método empleado.
2. Método de Trabajador funciona.
3. Método Trabajador completa el trabajo y luego la ejecución devuelve al llamante método.


Cuando se produce una excepción, esta secuencia cambia:
* excepción es lanzada y, o bien:
   - Un objeto especial de excepción se pasa a un método especial similar bloque catch en el método actual
      o
   - La ejecución vuelve al método de llamada


### Tipos de Excepciones

Las Tres Clases Herederas de Throwable:

![](http://www.mentoringit.com.mx/uploads/tutorial/50/fd5b8b9f8adeac1d7a8761c627cd3462.png)

* Error
  - Normalmente error externo irrecuperable
  - No checado
* Excepción en tiempo de ejecución (RuntimeException)
  - Típicamente Errores de programación
  - No checado
* Excepción
  - Error recuperable
  - Checked (debe ser cachado o Lanzarlo)



### Error

![](https://snag.gy/QLAK71.jpg)

**OutOfMemoryError** es un error. Throwables de tipo de Error se utilizan normalmente para las condiciones excepcionales que son externos a la aplicación, y que la aplicación por lo general no pueden anticipar o recuperarse.

El ejemplo mostrado aquí tiene un bucle infinito que añade continuamente un elemento a un ArrayList, garantizando que la JVM se quedará sin memoria. El error se lanza la pila de llamadas, y ya que no está sujeta a ninguna parte, que se muestra en la consola como se muestra a continuación.

Lista cuenta ahora con 240 millones de elementos!
Lista cuenta ahora con 250 millones de elementos!

```java
Excepción en el hilo java.lang.OutOfMemoryError "principal": espacio de almacenamiento dinámico de Java
en java.util.Arrays.copyOf (Arrays.java:2760)
en java.util.Arrays.copyOf (Arrays.java:2734)
en java.util.ArrayList.ensureCapacity (ArrayList.java:167)
en java.util.ArrayList.add (ArrayList.java:351)
en TestErrors.main (TestErrors.java:22)
```

### Unchecked

Ocurren debido a errores en la codificación del programa (bugs, acceso a métodos privados, pasar parámetros incorrectos a un método).



### Checked

Ocurren debido a factores externos que no se pueden prevenir en nuestro programa (problemas de conexión de red, errores en BD, ingreso de información errónea).

Las excepciones en java se pueden manejar de tal forma que la ejecución del programa no termine de forma inesperada. Para dicho tratamiento existen los bloques de código try-catch.

Diagrama de un programa que puede lanzar una excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/0b7e7fb39b809fbb4228c6bdba2b6960.png)

A continuación mostramos el código que representa al diagrama de flujo anterior.

Programa sin manejar la excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/998ef31c9d85b55df56d4736a4843bb6.png)

Si ejecutamos el programa anterior, la consola mostrará un mensaje difícil de entender por el usuario final, como se muestra en la Fig. 4.

 Excepción sin tratar enviada a la consola por la JVM.


![](http://www.mentoringit.com.mx/uploads/tutorial/50/106d231b362b43f70588d12f25098292.png)

Programa con el manejo de la excepción. Las excepciones en Java se tratan con el uso de bloques try-catch, la clase madre de todas las excepciones es Exception del paquete java.lang.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/375f5f5f0227f2d06bb4c9cc3c490b24.png)

Si tratamos la excepción podemos mostrar al usuario final un mensaje más amigable.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/9f9511feddc001c8255c7df8e4491abf.png)


### Mejores prácticas

* Detectar la excepción lanzada real, no la excepción o superclase throwable.
* Examine la excepción de averiguar el problema exacto por lo puede recuperar limpiamente.
* No es necesario para coger todas las excepciones.
   - Un error de programación no deben recibir manejado. Debe ser fijo.
   - Pregúntese: "¿Esta Excepción representan el comportamiento que quiero que el programa se recupere?"

###Resumen de los tipos de excepción

Un Throwable es un tipo especial de objeto Java:

* Sólo un tipo de objeto se utiliza como argumento en una cláusula catch
* Sólo un tipo de objeto que puede ser "arrojado" al método de llamada
* Tiene Throwable dos subclases:
  - Error 
     - Se emite automáticamente al método de llamada si se crea
  - Excepción
     - Debe ser lanzado explícitamente al método de llamada
O
     - Atrapados usando un bloque intento de captura
     - Tiene una RuntimeException subclase que se lanza de forma automática para el método de llamada

Las excepciones nos permiten tratar de forma adecuada los comportamientos inesperados que nuestro programa pueda presentar en tiempo de ejecución.  Siempre que tratemos una excepción se debe enviar a log o a consola el detalle de la excepción. 