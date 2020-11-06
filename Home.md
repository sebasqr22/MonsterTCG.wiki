Welcome to the MonsterTCG wiki!
# Breve Descripción del problema:

Para el proyecto #1 del curso Datos 1 nos asignaron la creación de un juego de cartas llamado Monster TECG. 

### ¿De qué se trata el juego?

El juego consiste en una pelea de cartas 1 vs 1 donde cada jugador tiene un deck(mazo) de cartas para hacer que la vida del oponente llegue a 0. 

### Gameplay:
	
El jugador empieza con 1000 de vida y 200 de maná. El maná es utilizado para poder utilizar las cartas y el máximo de maná es 1000. 
El maná incrementa en un 25% cada turno.

Cada jugador empieza con 16 cartas en el mazo y 4 en la mano.Y en cada turno el jugador puede hacer 4 cosas:
* Elegir una carta, solo si el maná es mayor o igual al costo de mana de la carta.
* Tomar una carta del mazo, mientras que en la mano tenga menos de 10 cartas.
* Moverse a través de la mano, puede ir hacia adelante o hacia atrás.
* Saltarse el turno, este no tiene restricciones.
	

### Cartas: 
En el juego hay un total de 30 cartas las cuales están divididas en 3 tipos:
* Esbirros:
   * Tienen una puntuación de daño y costo de maná.
   * Los tipos de esbirros son:
     * Caballero: 
       * Daño: 50
       * Maná: 50
     * Zombie:
       * Daño: 100
       * Maná: 80
     * El Monstruo Morado
       * Daño: 300
       * Maná: 500
     * Albino:
       * Daño: 80
       * Maná: 60
     * Golem:
       * Daño: 150
       * Maná: 150
     * El mago:
       * Daño: 120
       * Maná: 100
     * El bicho CR7
       * Daño: 240
       * Maná: 300
     * Kratos:
       * Daño: 200
       * Maná: 250
     * El bromas:
       * Daño: 150
       * Maná: 100
     * Conejo Malo:
       * Daño: 100
       * Maná: 100

* Hechizos:
  * Utilizan magia para causar un efecto en el enemigo o hacerle daño y tienen un costo de maná.
  * Los tipos de hechizo son:
    * Congelar: El siguiente jugador no puede atacar el siguiente turno.
      * Maná: 150
    * Curar: Se cura en una cantidad variable, la vida del jugador (100-300)
      * Maná: 400
      * Cura: 250
    * Poder supremo: en el siguiente turno, el jugador puede invocar 3 cartas consecutivas sin importar el nivel de mana 
      * Maná: 500
    * Robar carta: roba una carta aleatoria del otro jugador. 
      * Maná: 200
    * El rayo: lanza un rayo al oponente quitándole vida.
      * Daño: 100
      * Maná: 50
    * COVID-19: baja un poco la vida del oponente 
      * Daño: 100
      * Maná: 50
    * Veneno: lanza un frasco de veneno que dañara al jugador
      * Daño: 200
      * Maná: 230
    * Bola de fuego: lanza una bola de fuego al enemigo quitándole vida.
      * Daño: 80 
      * Maná: 50
    * Escudo: El jugador que usa este hechizo no podrá tomar daño por 1 turno.
      * Maná: 150
    * Bulum Bulum: Aumenta el daño del siguiente esbirro en un 30%
      * Maná: 200

* Secretos:
  * Al usar un secreto se pone una condición en la partida y cuando esa condición se cumpla, se activará el secreto.
  * Los tipos de secretos son:
    * La Juve: Si el Bicho CR7 te hace un gol de chilena, el oponente pierde 200 de vida
      * Maná: 300
    * Bloqueo de hechizos: si el oponente usa un hechizo contra el jugador que utilizó este secreto, será denegado.
      * Maná: 200
    * Arjona: Si el oponente utiliza el esbirro Conejo malo, Arjona lo cancela.
      * Mana: 100 
    * ………………..


## ¿Cómo me conecto con el otro jugador?

El juego funciona utilizando sockets para comunicarse entre jugadores. Cuando se inicia la aplicación el jugador ingrese su username y después tiene la opción de ser host de una partida o unirse a una partida.
	Si se elige ser host,  se le asigna un puerto. Con este puerto y con el ip de host el jugador que elige unirse puede conectarse.

## Uso de JSON:

JSON es utilizado para comunicarse entre los jugadores serializando y deserializando JSONs utilizando jackson.
JSON también se utiliza para inicializar las cartas. Cuando empieza la aplicación las cartas son leídas de un archivo JSON para después ser utilizadas en la creación del mazo y de la mano del jugador.

# Diagramas de Clases: 

## Diagrama UML de la clase MenuInicial
![Diagrama UML de la clase MenuInicial](https://github.com/sebasqr22/MonsterTCG/blob/main/img/MenuInicial.png)

## Diagrama UML de uso de Sockets
![Diagrama UML de uso de Sockets](https://github.com/sebasqr22/MonsterTCG/blob/main/img/SocketsDiagram.png)

## Diagrama UML de uso de JSON
![Diagrama UML de uso de JSON](https://github.com/sebasqr22/MonsterTCG/blob/main/img/JsonDiagrama.png)

## Diagrama UML de uso de Estructuras de Datos
![Diagrama UML de uso de Estructuras de Datos](https://github.com/sebasqr22/MonsterTCG/blob/main/img/EstructurasDeDatos.png)
