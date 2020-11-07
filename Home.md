a. Breve descripción del problema

El programa es un juego de cartas de modalidad 1v1. El objetivo del juego es bajar la vida del jugador a 0 para ganar. Para ello cada jugador cuenta con una cantidad de 20 cartas, las cuales tendrá que usar para bajar en 1000 puntos la vida de su adversario. Cada carta tiene características especiales que las harán útiles durante el juego. Principalmente existen 3 tipos de cartas: Esbirros,Hechizos y Secretos. El uso de cada carta tiene un coste en maná, el cual se regenerará en un 25% cada turno hasta llenar su máximo(2000). Además para mayor análisis de jugadas cada jugador dispone de un historial de cada jugada que se ha llevado al cabo en el juego.

b. Diagrama de clases en formato JPEG o PNG
![](https://i.ibb.co/RBHpP69/Diagrama-Clases-proyecto1-2.png)


c. Diagrama de arquitectura en formato JPEG o PNG.
![](https://i.ibb.co/48D2k3c/Diagrama-de-arquitectura.png)
d. Descripción de las estructuras de datos desarrolladas.

Pila: Para el deck se utilizó el concepto de una pila, la cual permite sacar una carta (la que está arriba) por cada turno. El jugador no será capaz de sacar ninguna otra carta que no sea esta. La pila se construye previo al inicio del juego y en pleno juego no se pueden apilar más cartas dejando una pila de máximo 20 cartas. De estas 20 cartas, 4 automáticamente se pondrán en disposición del jugador. La pila es un Array de objetos(Cartas), con su tamaño previamente definido. Encontramos esto una cualidad muy cómoda ya que el JSON era en principio un Array con todas las cartas, que podemos estructurar en una pila.

Lista Doblemente Enlazada: En el código hay dos listas doblemente enlazadas, una de ellas encadena eventos y mantiene un registro de las jugadas que sucedieron en durante el turno del adversario y el turno de uno. Se eligió este tipo de listas para una mayor facilidad de navegación a través de los eventos. El GUI interactúa directamente con esta lista de eventos. Por otro lado las cartas dentro de la mano son una lista doblemente enlazada. Esta lista no interactúa con el GUI simplemente agiliza la logística que teníamos pensada para el manejo de las manos. Hace más fácil para una clase administradora la navegación a través de una mano de cartas.

e. Descripción detallada de los algoritmos desarrollados.

El juego está principalmente dividido en tres partes. El GUI, el juego y la conectividad. El GUI incluye archivos fxml que definen cómo se verá una Ventana determinada, una clase que se encarga de llamar o utilizar a este archivo, y una clase que maneja eventos dentro de la ventana. El juego en sí tiene dos clases principales que se llaman Game Handler y Game Controller. El Game Handler se encarga de manejar toda la logística de juego, cambios efectuados e información que Game Controller efectúe cambios pertinentes en el GUI y posteriormente envíe la información de jugada al contrincante. Se podría decir que el game Handler será quién maneja absolutamente todos los datos del juego y enviará la información necesaria para que el Game Controller para que este sepa con exactitud qué debe de mostrar. Entre las clases que Game Handler utiliza para manejar el juego están player, Deck, Hand las cuales indirectamente usan otras. Player contiene la información de las cualidades propias de un jugador como vida y maná. Las clases Deck, Hand se apoyan en Card y HandCard para administrar debidamente el flujo de cartas que tienen los jugadores. El Game Controller, como se dijo posteriormente, maneja ventanas y la actividad que un usuario es capaz de apreciar. El Game Controller interpretará lo sucedido y mantendrá un registro cuantitativo de todo lo que Game Handler está procesando, para posteriormente mostrar al usuario de manera agradable lo sucedido. Por esto, una vez iniciado el juego, el usuario interactuará principalmente con estas dos clases ya que tienen una interacción logística/GUI que permite un juego agradable. La conectividad es la encargada de mantener una comunicación entre usuarios. También administrará el flujo de los datos, pues es quien establece un puente entre un anfitrión y un cliente y se encarga de comunicarle al Game Handler y a Game Controller que sucedió en la jugada del enemigo.

f. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la
sugerencia de cómo gestionarlos en el futuro.

Principalmente entre los retos que tuvimos fueron la implementación de nuevos conceptos que ambos desconocíamos y a los cuales debíamos adaptarnos. Otro reto que también podría ser considerado una fortaleza era que ambos integrantes eran muy hábiles en diferentes ámbitos, lo que permitía una complementación ideal, sin embargo a la hora de trabajar en conjunto hacía más difícil un entendimiento entre que pensaba el uno y el otro. Otro reto fue el uso de JavaFX el cuál fue más complicado al inicio, pero una vez superado no hubo mayor complicación. En general el reto fue adaptarnos a nuevos conceptos, nuevas ideas y combinar de manera eficiente ambas destrezas, pero todos los retos fueron superados con el tiempo y la buena comunicación

g. Plan de Iteraciones
![](https://i.ibb.co/L5C4jWh/Plan-de-Iteraciones.png)

h.AZUREDEVOPS

[AZURE LINK](https://dev.azure.com/marchotm001/ProyectoCE/_workitems/recentlyupdated/)
