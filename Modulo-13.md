###Topics

* • Handling errors: an overview
* • Propagation of Exceptions
* • Catching and throwing Exceptions
* • Multiple Exceptions and Errors




Fig. 1. Diagrama de tipos de excepciones en Java (Solo se muestran las más generales).

![](http://www.mentoringit.com.mx/uploads/tutorial/50/fd5b8b9f8adeac1d7a8761c627cd3462.png)

Checked: ocurren debido a factores externos que no se pueden prevenir en nuestro programa (problemas de conexión de red, errores en BD, ingreso de información errónea).

Unchecked: ocurren debido a errores en la codificación del programa (bugs, acceso a métodos privados, pasar parámetros incorrectos a un método).

Las excepciones en java se pueden manejar de tal forma que la ejecución del programa no termine de forma inesperada. Para dicho tratamiento existen los bloques de código try-catch.

Fig.2. Diagrama de un programa que puede lanzar una excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/0b7e7fb39b809fbb4228c6bdba2b6960.png)

A continuación mostramos el código que representa al diagrama de flujo anterior.

Fig. 3. Programa sin manejar la excepción.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/998ef31c9d85b55df56d4736a4843bb6.png)

Si ejecutamos el programa anterior, la consola mostrará un mensaje difícil de entender por el usuario final, como se muestra en la Fig. 4.

Fig. 4. Excepción sin tratar enviada a la consola por la JVM.


![](http://www.mentoringit.com.mx/uploads/tutorial/50/106d231b362b43f70588d12f25098292.png)

Fig. 5. Programa con el manejo de la excepción. Las excepciones en Java se tratan con el uso de bloques try-catch, la clase madre de todas las excepciones es Exception del paquete java.lang.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/375f5f5f0227f2d06bb4c9cc3c490b24.png)

Fig. 6. Si tratamos la excepción podemos mostrar al usuario final un mensaje más amigable.

![](http://www.mentoringit.com.mx/uploads/tutorial/50/9f9511feddc001c8255c7df8e4491abf.png)

Conclusión: Las excepciones nos permiten tratar de forma adecuada los comportamientos inesperados que nuestro programa pueda presentar en tiempo de ejecución.  Siempre que tratemos una excepción se debe enviar a log o a consola el detalle de la excepción. 