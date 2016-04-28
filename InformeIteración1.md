### Respecto el diseño del motor
Para la resolución de esta iteración del TP Grupal se plantearon 2 diseños distintos, el primero ([Branch Testing](https://github.com/eduardoneira/template-tp-grupal/tree/testing)) consistía en juegos basados en estados. El problema que se vió en esto es que por cada estado se redefinia cada comando. Este diseño se dejó de lado ya que parecía que iba a ser poco escalable para las siguientes iteraciones.

Para el segundo diseño ([Branch Testing2](https://github.com/eduardoneira/template-tp-grupal/tree/testing2)) se aplicó una solución mas orientada a objetos, donde estos interactúan entre si mediante Actions. Estas Actions podrán ser activas (Pick, Move) o pasivas (BeMoved, BeOpened). Estas actions extenderán un Handler de las mismas. Los objetos también podrán tener Abilities, como poder tener hijos o padres, y distintas funciones de control. Los objetos concretos (Door, Player) implementarán objetos mas generales.

### Respecto la interacción Server-Client
El Server carga en distintos threads los juegos pedidos por el Client, controlando que un juego solo se cargue una vez. Cuando el Client le pida al Server que cierre el juego, este elimina al thread y cierra los sockets. El Game procesará las cadenas que envía el cliente y buscará sus Keywords, que se traducirán en comandos y objetos.
