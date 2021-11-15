Welcome to the tictactoe wiki!

List of requirements:

* Requirement 1 - a mark can be made on any empty space of a 3x3 grid
  1. **When** a mark is made anywhere outside the X axis **then** RuntimeExcecption is thrown.
  2. **When** a mark is made anywhere outside the Y axis **then** RuntimeExcecption is thrown.
  3. **When** a mark is made anywhere on an occupied space **then** RuntimeExcecption is thrown.

* Requirement 2 - there should be a way to choose whether a player plays with X or O
  1. **When** player 1 chooses to be X **then** player 2 must be O.
  2. **When** player 1 chooses to be O **then** player 2 must be X.

* Requirement 3 - there should be a way to find out which player should play next
  1. **When** the game begins **then** the starting player should be determined.
  2. **When** the last turn was played by player 1 **then** the next turn should be player 2.
  3. **When** the last turn was played by player 2 **then** the next turn should be player 1.
