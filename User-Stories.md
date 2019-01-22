As a user, I want to place ships, so my opponent can shoot at them.
* In Board.java
    * Board()
    * placeShip()
    * getShips()
    * setShips()
* In Result.java
    * getLocation()
    * setLocation()
* In Ship.java
    * Ship(String kind)
    * getOccupiedSquares()

As a user, I want to be able to take a guess at where my opponent’s battleships are, so I can sink them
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

As a user, I want to know if my shots return a hit or miss, so I can know if they sink a ship.
* In Result.java
    * getResult()
    * getAttacks()
    * getShip()
    * setShips()
    * getLocation()
* In Ship.java
    * getOccupiedSquares()

As a user, I want to know if my shots have sunk all of their battleships, so I know that they have surrendered.
* In Board.java
    * getAttacks()
* In Result.java
    * getResult()
    * getShips()
