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


***Sprint 3***

**As a user, I want to be able to shoot the Minesweeper's Captain's Quarters and sink the whole ship.**
* in Board.java
    * attack() should be able to detect if a fired shot is a captain's quarter.
    * If the attack lands on a minesweeper's captain's quarter, notify the user and sink the ship by iterating through the ship's squares.
* in Ship.java
    * attack() needs to handle a hit on a Captain's quarters
* in AtackStatus.java
    * A status CAPHIT should be added to handle a captain's hit.
* in game.js
    * markHits() needs to handle a hit on the captain's quarters.
* in custom.css
    * The css tag for differentiating a Captain's quarters should be added. 

**As a user, I want to be able to shoot the Captain's Quarters twice to sink a Battleship or a Destroyer**
* in Board.java
    * attack() should be able to detect if a fired shot is a captain's quarter.
    * If the attack lands on a captain's quarter, and it has not been hit, set it to hit and notify the user.
    * If the captain's quarter has been hit, sink the rest of the ship.
* in Ship.java
    * attack(int x, char y) needs to handle a hit on a Captain's quarters
* in AtackStatus.java
    * A status CAPHIT should be added to handle a captain's hit.
* in game.js
    * markHits() needs to handle a hit on the Captain's quarters.
* in custom.css
    * The css tag for differentiating a Captain's quarters should be added. 

**As a user, I want to be able to activate a sonar pulse to reveal a portion of the map.**

* In custom.css
    * Add styling so that the user can see the result of a sonar pulse.
* In game.js
    * Add handling for a sonar attack so the front end can tell the back end to process a sonar attack
* In ApplcationController.Java
    * Modify the attack function so it can forward a sonar request
* In AttackGameAction.java
    * Add tracking for sonar so the game will know when to process a special sonar attack
* In Board.java
    * Add a sonar function that attacks in the correct pattern on the board
    * Add a sonar helper function that hijacks the attack function to register sonar hits
    * Modify attack so that it can handle sonar
* In Game.java
    * Modify the attack function to handle sonar attacks
* In index.ftl.hmtl
    * Add a checkbox so the user can toggle sonar attacks


*** Sprint 4 ***

**As a user, I want to be able to place a sub under and above water.**
* In game.js
    * Add a button to place the sub
    * Add a checkbox to toggle above/under water
    * Modify place to show the shadow of the ship
* In Board.java
    * Modify place ship to hanlde underwater ships
    * Modify attack to handle the sub CC
* In Ship.java
    * Modify place to handle sub
* In Index.html
    * Add button and chekcbox elements