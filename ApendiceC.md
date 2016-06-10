#Programas Para este curso Utiles
##Indispensables

1. JDK 7
2. NetBeans

##Opcionales

1. [Jeliot](https://cs.joensuu.fi/jeliot/downloads.php)


##Java SE Development Kid 7 (Aka JDK 7) Guia de instalcion


###En windows

[JDK 7](http://www.oracle.com/technetwork/es/java/javase/downloads/jdk7-downloads-1880260.html)

Una vez descargado según sea tu sistema operativo y version (32bits o 64bits) vamos a configurar las variables de entorno.


###PASO 1: CONFIGURAR LA VARIABLE JAVA_HOME

JAVA_HOME, es una variable de entorno del sistema que informa al sistema operativo sobre la ruta donde se encuentra instalado Java. Seguiremos la siguiente secuencia de pasos para configurar esta variable:

Abrimos el explorador de Windows o pulsamos sobre “Mi Pc”. Pulsamos sobre Equipo y con botón derecho del ratón o buscando el icono -> Propiedades -> Configuración avanzada / Cambiar configuración -> Opciones avanzadas -> Variables de entorno -> Nueva (Variables del sistema).

En otras versiones tenemos que llegar a Configuración avanzada del sistema /  Variables de entorno... -> Nueva (Variables del sistema).



Escribiremos en las cajas de texto que se muestran lo siguiente:

Nombre de variable: JAVA_HOME

Valor de variable: escribiremos aquí la ruta en que se haya instalado Java. Puedes consultarla en el propio explorador de Windows buscando la carpeta en que se ha instalado Java, que normalmente será del tipo C:\Program Files\Java\jdk1.7.0_72 ó C:\Program Files (x86)\Java\jdk1.7.0_72 o similar. Fíjate en la barra superior donde aparece la ruta y cópiala tal y como aparece ahí.

![Path_windows](https://kaanmutlu.files.wordpress.com/2013/04/set-java-home-2.jpg)

###PASO 2: CONFIGURAR LA VARIABLE PATH

PATH es una variable de entorno del sistema que informa al sistema operativo sobre la ruta de distintos directorios esenciales para el funcionamiento del ordenador. Vamos a añadir al contenido de la variable PATH el lugar donde se encuentran los ficheros ejecutables de Java necesarios para su ejecución, como el compilador (javac.exe) y el intérprete (java.exe). Seguiremos la siguiente secuencia de pasos para configurar esta variable.

Abrimos el explorador de Windows o pulsamos sobre “Mi Pc”. Pulsamos sobre Equipo -> Propiedades y con botón derecho del ratón o buscando el icono -> Configuración avanzada / Cambiar configuración -> Opciones avanzadas -> Variables de entorno -> buscamos en Variables del sistema la variable Path, pulsamos para seleccionarla y hacemos click en el botón Editar. Luego al final del contenido que ya exista, añadiremos un punto y coma y el texto %JAVA_HOME%\bin. No deben quedar espacios intermedios.

En otras versiones tenemos que llegar a Configuración avanzada del sistema /  Variables de entorno... -> buscamos en Variables del sistema la variable Path, pulsamos para seleccionarla y hacemos click en el botón Editar.

![](http://images2.hiboox.com/images/5015/diapo5a3cbe42130d3401c37214cfed341969.png?17)


Una vez concluido nos quedará similar a esto:

Nombre de variable       : PATH

Valor de variable             : C:\WINDOWS;C:\WINDOWS\system32;%JAVA_HOME%\bin

 

A modo de resumen de todo el proceso de configuración: hemos creado una variable de entorno llamada JAVA_HOME y hemos añadido una expresión a la variable PATH.

Asegúrate de que todo ha ido bien cerrando todas las ventanas y entrando a “Variables de entorno” para comprobar que aparece todo como hemos indicado. Si es así, ya tenemos Java instalado y configurado en nuestro ordenador.

##En MAC

1) [JDK 7](http://www.oracle.com/technetwork/es/java/javase/downloads/jdk7-downloads-1880260.html)

Una vez descargado según sea tu sistema operativo y version (32bits o 64bits) vamos a configurar las variables de entorno.



2) Abrir una consola de comandos (Terminal) [cmd + space bar, teclear Terminal]

![](https://snag.gy/Tl368g.jpg)

3) Editar el archivo .bash_profile con un editor de texto

> nano ~/.bash_profile

![](https://snag.gy/suDwZ0.jpg)

4) Definir la variable de entorno JAVA_HOME

> export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home"

> export PATH="$HOME/bin:$PATH:$JAVA_HOME/bin"

![](https://snag.gy/IAbjf5.jpg)

5) Guarda el archivo y ejecutar el siguiente comando para actualizar las variables de entorno

> source ~/.bash_profile

![](https://snag.gy/wcH3t2.jpg)

6) Para verificar la variable de entorno ejecutar el siguiente comando:

> echo $JAVA_HOME

![](https://snag.gy/fUYtv7.jpg)

#IDE De Desarrollo

[NetBeans](https://netbeans.org/downloads/7.4/index.html)

![](https://snag.gy/nsBUIx.jpg)

###Para el control de versiones de código GIT

[Git](https://git-scm.com/)

![](https://snag.gy/yFjMV3.jpg)

### Cliente Grafico de Git

[Git Kraken](https://www.gitkraken.com/)

![](https://snag.gy/p2zCQL.jpg)


###Jeliot

###Te enseño a jeliot

1. Descargalo de aqui [Jeliot](https://cs.joensuu.fi/jeliot/downloads/jeliot372.php)
1. Descomprime el zip
1. Abre una terminal  $ cd /Users/invitado/Downloads/Jeliot3.7.2
1. Teclea el sig comando:  $java -jar jeliot.jar 

![](https://snag.gy/tBuqYS.jpg)

Saldra el siguiente programa

![](https://snag.gy/Wutys8.jpg)

Abre de los ejemplos el de ifthenelse...

![](https://snag.gy/suR73F.jpg)

Dale compilar y luego Animar

![](https://snag.gy/25JRxN.jpg)


Analizalo, entiendelo y Disfrutalo!!

![](https://snag.gy/8aLOmb.jpg)