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

**As a user, I want to be able to take a guess at where my opponent’s battleships are, so I can sink them**
* In Board.java
    * Board()
    * attack()
    * setAttacks()
    * getShips()
* In Result.java
    * setResult()
    * getLocation()
* In Ship.java
    * getOccupiedSquares()

**As a user, I want to know if my shots return a hit or miss, so I can know if they sink a ship.**
* In Result.java
    * getResult()
    * getAttacks()
    * getShip()
    * setShips()
    * getLocation()
* In Ship.java
    * getOccupiedSquares()

**As a user, I want to know if my shots have sunk all of their battleships, so I know that they have surrendered.**
* In Board.java
    * getAttacks()
* In Result.java
    * getResult()
    * getShips()
