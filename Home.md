# Welcome to the MONSTER-TECG- wiki!

***

## a. Breve descripción del problema
Este trabajo corresponde a un videojuego tipo TCG de dos jugadores en la red con modalidad de 1 vs 1.
El videojuego se comunicara por medio de socket y uno de los jugadores hará de anfitrión para el servidor.
Cada jugador tendrá una deck de 16 cartas, iniciara la partida con 4 en la mano y tiene permitido un máximo de 10 cartas en la mano.
El deck esta dividido en tres tipos: esbirros, secretos y hechizos
Los esbirros son las cartas que tendrán el principal papel en el ataque donde cada uno tendrá una vida y ataque definido.
Los secretos son cartas con efectos especiales que se activaran según un evento especifico de la partida.
Los hechizos son cartas con efecto que se activan al momento de invocarlas.
Todas las cartas requieren que el usuario tenga suficiente mana para activarlas/invocarlas, el máximo de mana serán 1000 y se regenera un 25% cada turno.

***
## b. Diagrama de clases

[[https://github.com/LuisDiego10/MONSTER-TECG-/blob/main/Diagrama%20proyecto%20%20Monster%20TECG%20.png]]

***

## c. Diagrama de arquitectura en formato JPEG o PNG.
## d. Descripción de las estructuras de datos desarrolladas.
### d.1 Listas Doblemente Enlazadas
Una lista doblemente enlazada es una estructura de datos que consiste en un conjunto de nodos enlazados secuencialmente. Cada nodo contiene tres campos, dos para los llamados enlaces, que son referencias al nodo siguiente y al anterior en la secuencia de nodos, y otro más para el almacenamiento de la información (en este caso un entero). El enlace al nodo anterior del primer nodo y el enlace al nodo siguiente del último nodo, apuntan a un tipo de nodo que marca el final de la lista, normalmente un nodo centinela o puntero null, para facilitar el recorrido de la lista. Si existe un único nodo centinela, entonces la lista es circular a través del nodo centinela.
Debido a esta estructura de nodos, se permite recorrer la lista en cualquier dirección (hacia adelante o hacia atrás) por lo que presenta algunas ventajas con respecto a otras opciones.
### d.2 Listas Circulares Doblemente Enlazadas
Esta lista es utilizada
### d.3 Pila
Esta lista es utilizada
## e. Descripción detallada de los algoritmos desarrollados.
## f. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.
 