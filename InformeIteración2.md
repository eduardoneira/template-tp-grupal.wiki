##MODELO ITERACIÓN NUMERO 2

Si bien en sí, la lógica no se cambio mucho con respecto a la iteración anterior, se destacan un par de cambios que repercutieron en la estructura del proyecto. 
En primer lugar, se agregaron las interfaces y la modalidad de procesar los juegos. Esto tuvo un impacto directo en la modalidad “objetosa” con la que los tratábamos.

Un cambio que sigue inestable en el desarrollo, es la necesidad impuesta de tratar con los juegos específicamente como “jars”. Para esta versión, no llegamos a poder hacer de forma prolija para que genere los mencionados elementos. Como forma provisional, a menos que no afecte de forma futura al proyecto, se decidió agregar un script armado en bash, de tal forma de generar de forma externa antes de comenzar la ejecución del proyecto. Esto se resolvió de esta forma por dos razones:

1) Se supone que solo se deberá generar el "jar" una vez (en el momento que se instala por primera vez, ya que no se necesita volver a generar cambios en el proyecto).

2) La forma de procesar los archivos de juegos, es decir, las declaraciones del juego, son independientes del modo en que se ejecutan los mismos. Expresado de forma más técnica, si bien hoy se tratan jars, si el día de mañana se trata con otro tipo de archivos, se deberá cambiar únicamente la forma en que se cargan los mismos (Game loader).

Uno de los requisitos que casi no tuvo impacto sobre nuestro diseño es la generalización de objetos del juego. No se puede afirmar lo mismo de los comandos. 

En relación a los comandos, se sigue buscando la forma de generalizarlos, si bien el problema no es como se desempeñan, siguen teniendo una acotada forma de llamarlos y de devolución de mensajes. Dicho de otra forma, si bien el comportamiento de los objetos se logró realizar de forma correcta (ej, cualquier objeto movible se puede mover), sigue faltando una “relación” entre el nombre de invocación de parte del juego (input) con el comando, y lo mismo para el output.

A pesar de estos puntos débiles, se destacan la moldeabilidad de los objetos y la flexibilidad para resolver los puntos débiles (no faltaron por “dureza” del código sino por falta de tiempo para implementarlos).
