Estos tres comandos tienen propósitos completamente diferentes. No son ni remotamente parecido.

##git revert

Este comando crea un nuevo commit que deshace los cambios de una commit anterior. Este comando agrega al historial proyecto (no modifica el historial existente).

###git checkout

This command checks-out content from the repository and puts it in your work tree. It can also have other effects, depending on how the command was invoked. For instance, it can also change which branch you are currently working on. This command doesn't make any changes to the history.

Este comando comprueba el contenido del depósito y lo pone en su árbol de trabajo. si no habias confirmado con commit tus ultimos cambios este comando los "plancharia".

También puede tener otros efectos, dependiendo de cómo se invoca el comando. Por ejemplo, también puede cambiar la rama que está trabajando en ese momento. Este comando no realiza ningún cambio en el historial.

###git reset

Este comando es un poco más complicado. Lo que realmente hace un par de cosas diferentes dependiendo de la forma en que se invoca. Modifica el índice (la denominada "área de ensayo"). O cambia que practican una cabeza rama está apuntando. Este comando puede alterar la historia existente (cambiando el commit que una rama referencias).

El uso de estos comandos

Si se ha hecho en alguna parte de la historia del proyecto de un commit y posteriormente decide que el commit no iba y por lo tanto no se debería haber hecho, y luego revertir git es el workspace. Se deshará los cambios introducidos por la entrega mala, registrando el "deshacer" en la historia.

Si ha modificado un archivo en su directorio de trabajo, pero no ha cometido el cambio, entonces se puede usar git checkout para obtener una copia recién salida de repositorio del archivo.

Si ha hecho una confirmación, pero no ha compartido con nadie y usted decide que no lo quiere, entonces puede utilizar git reset para volver a escribir la historia para que se vea como si nunca ha hecho que cometió.

Estos son sólo algunos de los posibles escenarios de uso. Hay otros comandos que pueden ser útiles en algunas situaciones, y los tres comandos anteriores tienen otros usos.