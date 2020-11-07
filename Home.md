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

[[https://github.com/LuisDiego10/MONSTER-TECG-/blob/main/resources/Images/Diagrama%20proyecto%20%20Monster%20TECG%20.png]]
***
## c. Diagrama de arquitectura en formato JPEG o PNG.
[[https://github.com/LuisDiego10/MONSTER-TECG-/blob/main/resources/Images/Diagrama%20de%20Arquitectura.png]]
***

## d. Descripción de las estructuras de datos desarrolladas.
### d.0 Arrays
Un array Java es una estructura de datos que nos permite almacenar una lista de datos de un mismo tipo. Esta es una estructura de datos simple de programar, por lo que presenta ventajas en cuanto a la utilización de métodos para realizar distintas tareas. Si bien es cierto esta estructura de datos no es la opción más eficiente para algunas tareas ya que son más lentos y presenta problemas con respecto a la memoria. En "MONSTERTECG!" será utilizada como una forma simple para almacenar datos temporales y que no requieren mucha memoria y de esta forma hacer más sencillo el trabajo en ellas. El Array "table" será utilizado para almacenar las cartas que se encuentran en juego y presenta una longitud de 4 por lo que no consumen muchos recursos.   
### d.1 Listas Doblemente Enlazadas
Es una estructura de datos que consiste en una lista lineal en la que cada nodo (Los nodos son puntos de unión o intersección de elementos) tiene dos enlaces, uno al nodo siguiente, y otro al anterior. Las listas doblemente enlazadas no necesitan un nodo especial para acceder a ellas, pueden recorrerse en ambos sentidos a partir de cualquier nodo, esto es porque a partir de cualquier nodo, siempre es posible alcanzar cualquier nodo de la lista, hasta que se llega a uno de los extremos.
Debido a esta estructura de nodos, se permite recorrer la lista en cualquier dirección (hacia adelante o hacia atrás) por lo que presenta algunas ventajas con respecto a otras opciones. Para "MONSTERTECG!" es necesario la realización de un historial de jugadas donde se deben almacenar todos lo sucedido en turnos anteriores con detalle, ya acceder a ellos directamente.
### d.2 Listas Circulares Doblemente Enlazadas
Una estructura muy similar a la anterior son las Listas Circular Doblemente Enlazadas. En una lista enlazada doblemente circular, cada nodo tiene dos enlaces, similares a los de la lista doblemente enlazada, excepto que el enlace anterior del primer nodo apunta al último y el enlace siguiente del último nodo, apunta al primero. Este tipo de estructura de datos será utilizada para la elaboración del Mano de Cartas en "MONSTERTEG!" por las ventajas que presenta y su nodos especiales, permite acceder a cualquiera de las cartas cuando sea necesario.
### d.3 Pila
Una pila es un tipo especial de lista abierta en la que sólo se pueden insertar y eliminar nodos en uno de los extremos de la lista. Estas operaciones se conocen como "push" y "pop", respectivamente "empujar" y "tirar". Además, las escrituras de datos siempre son inserciones de nodos, y las lecturas siempre eliminan el nodo leído.
Estas características implican un comportamiento de lista LIFO (Last In First Out), el último en entrar es el primero en salir. Esta característica permite que sea la mejor opción para implementarla en el Deck de "MONSTERTECG!" ya que este se manejará como una pila de cartas de una longitud máxima de 16 donde la ultima carta en entrar es la primera en salir, cualidad típica en los juegos de cartas tradicionales. 
## e. Descripción detallada de los algoritmos desarrollados.
### e.0 Patrones de diseño
Los patrones de diseño son unas técnicas para resolver problemas comunes en el desarrollo de software y otros ámbitos referentes al diseño de interacción o interfaces. Estos identifican problemas en el sistema y proporciona soluciones apropiadas a problemas generales a los que se han enfrentado los desarrolladores durante un largo periodo de tiempo, a través de prueba y error. Estos patrones de diseño se dividen en 3 tipos: Creacionales, Estructurales y de Comportamiento.
#### e.0.1 Factory Method
Este patrón de diseño es del tipo creacional que proporciona una interfaz para crear objetos en una superclase, mientras permite a las subclases alterar el tipo de objetos que se crearán.
Esta este tipo de patrón presenta distintas ventajas, por ejemplo:
*Evita un acoplamiento fuerte entre el constructor y los objetos creados.
*Permite mover código de creación de objetos a un lugar del programa, haciendo que el código sea más fácil de mantener. 
*Principio abierto/cerrado, permite incorporar nuevos tipos de objetos em el programa sin descomponer el código de cliente existente.
Por estas razones el patrón de diseño "Factory" ya que este se encarga de la serialización y deserialización masiva de datos a través de un método que incorpora el Jackson, además se encarga de la creación de objetos que se transmiten al JSON, también es utilizado para realizar la randomización de las cartas que se almacenan en el deck a través de un algoritmo creado con este objetivo.
 #### e.0.2 Observer
Un Observer se encarga de notificar a los diversos objetos que lo requieran que ha sucedido una accion especifica.
Para este proyecto se uso una modalidad del observer llamada lister, que se encarga de mantener el Socket en escucha siempre y que en vez de notifiar manda el mensaje obtenido al cliente, el cual se encarga de procesarlo.
## e.1 Algoritmo para la asignación de cartas aleatorias para cada uno de los jugadores
La randomización es una forma muy utilizada en las ciencias de programación para asignar características, creación de objetos, agregar elementos todo de manera aleatoria, lo que permite la simplificación de los procesos. Para "MONSTERTECG!" se requiere la asignación de cartas de forma aleatoria, por lo que se implementó un método de aleatoriedad llamado "RandomDeck" que se encarga de asignar cartas de forma aleatoria al deck de cada participante. Esto utilizando un ciclo muy popular en programación llamado for y el método de randInt.
## e.2 Algoritmo para la transmisión de mensajes a través del JSON
Para el proyecto se trabajo con un servidor y dos clientes que se comunican por medio de sockets los cuales nos permiten transmitir datos por medio de strings. Para ello es necesario transformar nuestros datos a una cadena de Strings, transmitirlos, y codificarlos al dato original. Para lograr esto usamos el formato de Json donde las clases se pueden describir por medio de Strings y para serializarlos y deserializarlos hacemo uso de Jackson. Con ello logramos mandar una copia de los objetos del servidor a los clientes, y una vez estos tengan los datos pueden mandar una cadena simple al servidor para determinar las ordenes sin necesidad de serializar.
## f. Implementaciones externas
### JSON
Json es una API en Java la cual se utiliza para convertir objetos de Java a Json (una serialización) o también de Json a Java (una deserialización). En esta clase, se representa un tipo de dato simple como lo son los Integers, Strings, Double, entre otros. En esta ocasión, se utiliza para almacenar y extraer los datos de las cartas como su nombre, el costo de maná y su efecto. Algunas ventajas es que es mucho más fácil de leer que XML, se parsea bastante rápido, es muy ligero en las transmisiones, entre otras.
### Jackson
Jackson es una librería java que permite convertir clases a texto JSON y viceversa. Su funcionalidad es muy similar a Json, sin embargo, cuando hay clases hijas, padres, interfaces o poliformismo es más sencillo utilizar Jackson al registrar previamente la jerarquía de clases. Se utiliza para serializar y deserializar la clase que contiene los datos.
### Log4J
Log4j es una biblioteca que permite a los desarrolladores escribir mensajes de registro cuyo propósito es dejar constancia en una determinada transacción en tiempo de ejecución. Fue uno de los primeros frameworks de log y hoy en día es uno de los más utilizados. En esta ocasión, ayuda a capturar y redactar errores que se lleguen a generar durante la ejecución del programa.
### GitHub
Github es un sistema de gestión de proyectos y control de versiones de código, una plataforma de red social diseñada para desarrolladores. Permite la contribución de un proyecto entre diferentes personas al mismo tiempo al poder modificar, quitar, agregar líneas de código simultáneamente. Se utiliza en este proyecto para planificar y realizar un seguimiento del trabajo, además que permite el trabajo en conjunto de una manera realmente sencilla y cómoda.
### Lucichard
Lucidchart es una herramienta de diagramación que permite colaborar en tiempo real, además de crear diagramas de flujo, organigramas, esquemas de sitios web, diseños UML, mapas mentales, entre otras muchas otras funciones de una manera fácil de comprender y de crear. En esta ocasión, se utilizó para crear los diagramas de clases basados en UML y para la creación del diagrama de arquitectura.
## g. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.
Durante el desarrollo del proyecto se superaron distintos retos que se interpusieron en el camino, algunos de ellos serían el aprendizaje y la investigación ardua para controlar lo mejor posible las oportunidades que ofrece un lenguaje tan extenso y complejo como Java, el tener en cuenta la ayuda de las diferentes personas involucradas y tener en consideración el tiempo y el esfuerzo de estas. Otro reto fue la creación de los atributos de las cartas en JSON y la aleatoriedad que requerían la aparición de algunas cartas. Además, la adición de un nuevo integrante y poner en contexto al mismo con lo avanzado e introducirlo para que la comprensión y la ayuda fuese la mejor.

Por supuesto que la gran ejecución de un proyecto verdaderamente extenso llevó a que se tenga un mejor entendimiento a un lenguaje nuevo como lo es Java, además el continuo aprendizaje de los socket los cuales ya habían sido explorados previamente. Por otro lado, al ser un trabajo en equipo, se aprende a escuchar las ideas que se generan y proponer mejoras en estas, además de comprender y apreciar el esfuerzo que se ha realizado por parte de todos los integrantes del proyecto. 

Estos retos son solo algunos de los muchos que sucedieron en el transcurso de este proyecto, sin embargo, basta con esfuerzo y dedicación para salir adelante y tener un progreso continuo, sacando el tiempo con antelación y entendiendo las responsabilidades de las personas con las que se trabaja. Algunos aspectos a mejorar pudiesen ser; mejorar la eficacia en cuanto a investigación de código se refiere, la implementación del mismo, la organización del tiempo, la expresión de ideas u opiniones que se originen, entre otras muchas otras en las que se pueda aprender de lo hecho y ejecutarlo con una eficacia y organización mejor.