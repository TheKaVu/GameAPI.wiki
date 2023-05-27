# GameState
## Info
GameState class is an abstract class used to create game states. The game state is the part of the game timeline, with specific duration expressed in time units. Those are of given length in milliseconds.

GameState object has predefined handler methods that are called on specific action:
* `onInit()` is called when the state is initialized
* `tick()` is called every time the time counter increases
* `onEnd()` is called when the state is terminated

> **Note:** This methods aren't declared abstract thus the override is optional. All three have empty bodies so do nothing.

There is also one other predefined method - `shouldEnd()`, which determines if the state should be terminated. It returns `false` by default.

## Usage
Best way to declare a game state is to make it a _public static final_ field and assign it an object of anonymous subclass of GameState class.

GameState anonymous subclass object declaration:
```java
public static final GameState MY_STATE = new GameState("My state", 15, 1000, false) {
    @Override
    public void onInit() {
        System.out.println("This state has just started.");
    }

    @Override
    public void tick() {
        System.out.println("A second has passed.");
    }

    @Override
    public void onEnd() {
        System.out.println("This state has just ended.");
    }
}
```

# GameStateTimer
## Info
GameStateTimer class is one of the key class for creating a game engine. It is a special timer that operates on GameState objects and gives ability to split the one game timeline into separate parts (game states) that differ from each other by the name, duration and happening events. That allows the user to precisely define what and when should happen in the game and control the timeline.

## Usage
### Instantiation
GameStateTimer object can be created using a constructor or fetched from the GameManager object usnig `GameManager.getGameStateTimer()` function. It is recommended to have one GameStateTimer per game for consistency and to avoid ambiguity.

```java
GameStateTimer gsTimer;
// Object creation
gsTimer = new GameStateTimer(this);
// Fetch from GameManager object
gsTimer = gameManager.getGameStateTimer();

```
> **Note:** GameStateTimer constructor has various overloads. One parameter they have in common is the plugin parameter.

### Control functions
Game control happens by using GameStateTimer dedicated methods:
* `.initialize` - initializes specified GameState object
* `.terminate` - terminates the current GameState and runs next from schedule if specified
* `.pause` - pauses the timer if running
* `.resume` - resumes the timer if paused

> **Note:** If timer runs no state (ex. if it was terminated) it runs the _`GameState.EMPTY`_ state which does nothing. Timer cannot hold the _null_ value for a state!