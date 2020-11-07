a. Breve descripción del problema

El programa es un juego de cartas de modalidad 1v1. El objetivo del juego es bajar la vida del jugador a 0 para ganar. Para ello cada jugador cuenta con una cantidad de 20 cartas, las cuales tendrá que usar para bajar en 1000 puntos la vida de su adversario. Cada carta tiene características especiales que las harán útiles durante el juego. Principalmente existen 3 tipos de cartas: Esbirros,Hechizos y Secretos. El uso de cada carta tiene un coste en maná, el cual se regenerará en un 25% cada turno hasta llenar su máximo(2000). Además para mayor análisis de jugadas cada jugador dispone de un historial de cada jugada que se ha llevado al cabo en el juego.

b. Diagrama de clases en formato JPEG o PNG
c. Diagrama de arquitectura en formato JPEG o PNG.
d. Descripción de las estructuras de datos desarrolladas.

Pila: Para el deck se utilizó el concepto de una pila, la cual permite sacar una carta (la que está arriba) por cada turno. El jugador no será capaz de sacar ninguna otra carta que no sea esta. La pila se construye previo al inicio del juego y en pleno juego no se pueden apilar más cartas dejando una pila de máximo 20 cartas. De estas 20 cartas, 4 automáticamente se pondrán en disposición del jugador. La pila es un Array de objetos(Cartas), con su tamaño previamente definido.

Lista Doblemente Enlazada: La lista doblemente enlazada encadena las cartas de la mano de uno de manera que se sabe toda la información de las cartas (Nombre, Descripción, daño...) incluido su de aparición. Para navegar a través de estas el jugador es capaz de hacer uso de los atributos previous y next que sabrán el orden exacto de las cartas tanto para delante como para atrás.

e. Descripción detallada de los algoritmos desarrollados.

El juego está principalmente dividido en tres partes. El GUI, el juego y la conectividad. El GUI incluye archivos 

f. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la
sugerencia de cómo gestionarlos en el futuro.
