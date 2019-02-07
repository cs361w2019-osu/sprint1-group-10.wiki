*Learnability*

Our battleship app aims to be very learnable through two major design features. The first is that our project follows the conventional battleship design, which many of our users will be familiar with. The second and strongest is our text log, which outputs messages and commands for the user to follow in order to be able to play the game successfully. Between the app's innate intuitiveness and "helping hand" in the form of our console log, the app will be very easy to pick up.

*Efficiency*

The app teaches users how to play very quickly, and the turnaround time is similarly fast. The console log prompts the user to click on the board, and the turnaround time on that action is however long it takes the user to decide where to fire their shot - i.e. a fundamental mechanic of the game. If our program does not delay of the player's decision making and action taking process at all, which it does, then it should be considered efficient.

*Memorability*

The user can reestablish proficiency very quickly through the included console log, which outputs instructions to the user.

*Errors*

The most notable error that a user can make is clicking on their own board when meaning to click on the opponent's board. While we can't stop users from physically clicking it, we can anticipate it and handle it in our code. For example, if we create an event that sends a message to the game log stating "Invalid location, please shoot again" when the user shoots their own board, then the error is functionally avoided.

If we approach the rest of the app with this mentality and create error handling events for notable cases, then our program will in theory be stable.

*Satisfaction*

For our game to be pleasant, it should match with people's preconceived idea of what Battleship should be. When people play Battleship, they are usually saying a coordinate to their opponent, who responds with either "Hit" or "Miss." We can simulate this experience by creating and labelling the axes on both the player and opponent boards with numbers and letters. Additionally, we can give a bit of character to the output log to give the feeling that the player is fighting a real opponent, with messages such as "You missed, thank god." or "Grrr, that's a hit. Why did you have to guess that space!" If we implement both of these, then our app should meet player's expectations of Battleship, and will leave satisfied.