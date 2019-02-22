**As a user, I want to place ships, so my opponent can shoot at them.**
* In Board.java
    * Board() creates a 2D array that represents the board. The X axis should be represented by the numbers 1-10, and the Y axis the letters 'A'-'J'.
    * placeShip() places a ship object at the passed coordinate arguments by iterating right on the board until the passed ship object's length is hit. If isVertical, iterate down the board instead.
    * getShips() 
    * setShips() 
* In Result.java
    * getLocation()
    * setLocation()
* In Ship.java
    * Ship(String kind) defines ship types as an object with a corresponding length integer. Minesweepers have length 2, destroyers length 3, battleships length 4.
    * getOccupiedSquares()
* In Game.java
    * randRow()
    * randCol()
    *randVertical()
  
**As a user, I want to be able to take a guess at where my opponent’s battleships are, so I can sink them**
* In Board.java
    * Board() Needs to initialise the attacks<>() and ships<>() lists.
    * attack() Needs to output a Result object based on whether an attack hit. This is determined by the list of ships in Board, and the list of attacks in Board.
    * setAttacks()
    * getShips()
* In Result.java
    * setResult() Needs to set the AttackStatus of an attack.
    * getLocation()
* In Ship.java
    * getOccupiedSquares()

**As a user, I want to know if my shots return a hit or miss, so I can know if they sink a ship.**
* In Result.java
    * getResult()
    * getAttacks() Needs to return the list of all attacks made.
    * getShip() needs to initialize a new ship object and pass it to setShip().
    * setShip() sets the properties of the accepted ship argument.
    * setShips()
    * getLocation()
* In Ship.java
    * getOccupiedSquares()

**As a user, I want to know if my shots have sunk all of their battleships, so I know that they have surrendered.**
* In Board.java
    * getAttacks() Needs to return the list of all attacks made
* In Result.java
    * getResult()
    * getShips()


**As a user, I want to be able to shoot the Captain's Quarters twice to sink a Battleship or a Destroyer**
* in Ship.java
    * attack(int x, char y) needs to handle a hit on a Captain's quarters
* in AtackStatus.java
    * CAPHIT status should be listed.
* in game.js
    * markHits() needs to handle a hit on the Captain's quarters.
* in Board.java
    * attack() needs to allow two clicks on the same square if the square is a Captain's quarters.

**As a user, I want to be able to activate a sonar pulse to reveal a portion of the map.**

