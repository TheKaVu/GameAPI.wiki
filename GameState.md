## Info
GameState class is an abstract class used to create game states. The game state is the part of the game timeline, with specific duration expressed in time units. Those are of given length in milliseconds.

GameState object has predefined handler methods that are called on specific action:
* `onInit()` is called when the state is initialized
* `tick()` is called every time the time counter increases
* `onEnd()` is called when the state is terminated