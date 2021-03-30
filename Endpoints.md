# Endpoints
The documentation provided in this page aims to better explain how the interface communicates with the [Engine](https://github.com/miguelcfsilva11/Hawkins_Chess-AI) itself.
The interface will rely on three of its diferent methods:
1. Get all the possible moves when someone desires to play a certain piece.
2. Make a move and update the board given its current state.
3. Get an answer from the AI whenever it is needed.

For each different method, it will be necessary to present the Engine with some information on key aspects of the game.
### Move Generation
In order to retrieve all possible moves to the user when playing a certain piece, it is crucial that we hold a record on Castling events and moves that have already happened. With that said, the function **move_generation** takes as parameters:
* **player** (and the color of its pieces).
* **board** (current game state).
* **last_move** (to check if _en passant_ is possible).
* **castling_chance** (information on whether the player has yet to castle and/or has move any other piece that restrains him from doing so).

The function **move_generation** returns a list of strings (that contains each single play in Coordinate Notation).

### Update Board
The current state of the board must be updated after every single move. To accomplish that, we first verify that the move played is in our **move generation**, in other words, we check whether the move is valid by searching for it in the list of all possible plays. In case we find it, then we must evaluate it and assign to it one of three different categories, those being:
1. **Promotion** - If a pawn reaches the other end of the board, then a promotion to a minor piece must occur and the player may be asked to which piece does he want to promote to.
2. **En Passant** -  If an _en passant_  happened.
3. **Step** - Any other move played, such as a capture or a simple movimentation.

The function **check_order** is called to assign these same attributes to each move. It takes as parameters the initial position of the piece that was moved (in Cooordinate Notation), and the final one along with a string that indicates which of the two players is expected to move. After doing so, the function **make_move** updates the board (being called with the following parameters):
* **player** (and the color of its pieces).
* **initial_pos** (piece's position before the move).
* **final_pos** (piece's position after the move).
* **order** (the category assigned to move).
* **board** (current game state).
* **letter** (a string that may be used when we encounter a "Promotion", that contains information on the piece that the user chose to promote to).

The function **make_move** returns the board (a string that represents our new game state).

### AI's Move
The AI's response works in a similar fashion to the **move_generation** function, as both take almost the exact same parameters. The search conducted by the AI (that can be activated by calling the **search** function) though, may also need a given **depth** to operate correctly, which is a static variable throughout the entire game (Note: the **depth** variable depends on the difficulty chosen by the user at the start of the match).

The function **search** returns the board (a string that represents our new game state), which is then converted to move that it made.

