##Vista lógica
Desde el punto de vista lógico se puede decir que para la resolución de esta iteración del TP Grupal se plantearon 2 diseños distintos, el primero ([Branch Testing](https://github.com/eduardoneira/template-tp-grupal/tree/testing)) consistía en juegos basados en estados. El problema que se vió en esto es que por cada estado se redefinia cada comando. Este diseño se dejó de lado ya que parecía que iba a ser poco escalable para las siguientes iteraciones.
Para el segundo diseño ([Branch Testing2](https://github.com/eduardoneira/template-tp-grupal/tree/testing2)) se aplicó una solución mas orientada a objetos, donde estos interactúan entre si mediante ActionHandler Estas acciones podrán ser activas (Pick, Move) o pasivas (BeMoved, BeOpened). Los objetos también podrán tener Abilities, como poder tener hijos o padres, y distintas funciones de control. Los objetos concretos (Door, Player) implementarán objetos mas generales.

## Vista de desarrollo
Desde el punto de vista de desarrollo es interesante ver la interaccion Server-Client. 
el usuario primero correrá un servidor, y por linea de comando podrá pedirle que cargue un juego de la siguiente forma “load game [gameName]”, , en caso de no haber error el server avisará en que port quedara cargado el thread del juego. Habrá un thread por cada Juego.
Luego, el usuario correrá un Client, en el cual debe pedirle que se conecte al port recibido, mediante“connect to [portNumber]”, a partir de este momento estará jugando.
Finalmente cuando se gana el juego o cuando al Server se le pida que cierre lo cierre, este elimina al thread y cierra los sockets. La interacción de los componentes se puede ver modelada:
![components](https://github.com/eduardoneira/template-tp-grupal/blob/develop/Diagrams/Components.jpg)

Vale aclarar que tanto el Servidor como el Client se encuentran en un mismo .jar, cada uno con su propio main, y que la configuración de los juegos se encuentra alojada en los constructores de las clases respectivas.

##Vista de procesos
Desde el punto de vista de los procesos, es interesante ver como funciona un pedido del cliente. En este caso veremos la parte general a los juegos del camino feliz del pedido de un cliente, es decir, el cliente hace un pedido correcto y recibe respuesta:
![CommandSequence](https://github.com/eduardoneira/template-tp-grupal/blob/develop/Diagrams/CommandSequence.jpg)

##Vista física

Desde el punto de vista físico el servidor y el cliente se encuentran en una misma computadora. Como el enunciado hace énfasis en el desarrollo del motor, pero no a que esto crezca, no se consideró tener una red.


##Vista+1 
Para esta vista se confeccionó el siguiente modelo de casos de uso:
![UseCase](https://github.com/eduardoneira/template-tp-grupal/blob/develop/Diagrams/UseCase.jpg)