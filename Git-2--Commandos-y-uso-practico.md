#Vamos entender git

Tenemos dos formas de iniciar un repositorio

1. Con  el comando git init que crearia un repositorio local
1. Clonando un repositorio remoto existente de github (Asi es como inicimos en nuestras practicas)

Una vez que ya tenemos nuestro repositorio (es decir una carpeta .git con la informacion de nuestro repositorio)

Lo que comunmente hariamos a los archivos de nuestro repositorio serian modificaciones, eliminar y/o agregar archivos.

es decir, realizarle cambios y almacenar estos cambios en el historial del controlador de versiones git para finalmente confirmar estos cambios en github nuestro repositorio central/remoto.

###¿Como trabajamos con esos cambios?

El comando 

>git status

Nos muestra el estado del repositorio, es decir que archivos han sido tocados con respecto a la ultima actualizacion que hemos dado al repositorios local(HEAD)

Sera nuestra tarea como desarrolladores analizar esta salida y seleccionar aquellos archivos que queremos agregar al ***stage area*** , esto se logra con el commando

> git add \<\<file.ext or Folder\>\>

Si lo que quieres es eliminarlo del stage area

> git chechout --<<Nombre del archivo>>

Una vez que seleccionamos que archivos queremos poner en el ***stage area*** confirmaran con con el  commando 


###git checkout

El comando git checkout sirve para movernos atravez de archivos, commits sobre branches.

Un checkout hace que todo el directorio de trabajo regrese al estado X. 

Esto puede ser util para estar en un estado viejo de nuestro proyecto sin alterar su estado actual de ninguna manera.

_$ checkout -- \<\<file\>\>_ permite ver una versión antigua de ese archivo en particular, dejando el resto de su directorio de trabajo sin tocar.

>git commit -m "Un mensaje Descriptivo"

Si lo que deseas es deshacer el commit usa (Solo se quita del area de commits, mas no se deshasen los cambios)

>git reset HEAD

es importante que los cambios que consideremos sean *"commiteadas"* en una unidad completa de modificaciones al proyecto

Siempre que hagamos un commit se creara una historia en el log del repositorio, para consultarlo tenemos el comando

>git log --oneline --decorate --all --graph  

En resumen el flujo basico es asi:

![](http://i.stack.imgur.com/XwVzT.png)




###--Comandos y uso--
![](https://snag.gy/snY3mP.jpg)


Estos tres comandos tienen propósitos completamente diferentes. No son ni remotamente parecido.

##git revert

Este comando crea un nuevo commit que deshace los cambios de una commit anterior. Este comando agrega al historial proyecto (no modifica el historial existente).

###git checkout

Este comando comprueba el contenido del repositorio (Local) y lo pone en tu árbol de trabajo. si no habias confirmado con commit tus ultimos cambios este comando los "plancharia".

También puede tener otros efectos, dependiendo de cómo se invoca el comando. Por ejemplo, también te puede cambiar a un branch.

Este comando no realiza ningún cambio en el historial.

###git reset

Este comando es un poco más complicado. puede hacer cosas diferentes dependiendo de la forma en que lo invoques.

Modifica el índice (la denominada "área de trabajo"). 
O cambia que practican una cabeza rama está apuntando. 

Este comando puede alterar la historia existente (cambiando el commit que una rama referencias).

###El uso de estos comandos

Si se ha hecho en alguna parte de la historia del proyecto de un commit y posteriormente decide que el commit no iba y por lo tanto no se debería haber hecho, y luego revertir git es el workspace. Se deshará los cambios introducidos por la entrega mala, registrando el "deshacer" en la historia.

Si ha modificado un archivo en su directorio de trabajo, pero no ha cometido el cambio, entonces se puede usar git checkout para obtener una copia recién salida de repositorio del archivo.

Si ha hecho una confirmación, pero no ha compartido con nadie y usted decide que no lo quiere, entonces puede utilizar git reset para volver a escribir la historia para que se vea como si nunca ha hecho que cometió.

Estos son sólo algunos de los posibles escenarios de uso. Hay otros comandos que pueden ser útiles en algunas situaciones, y los tres comandos anteriores tienen otros usos.