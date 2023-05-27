## GameManager class
GameManager class is the center of this whole API. It collects almost all necessary tools for the full game management. It is fine to store GameManager object in a variable as shown below, although, it is more recomended to store it in a static final field instead. This is because of the concept of GameManager as a *one* and *permament* tool for controlling the whole game. Best practice is to declare it in main plugin class.

GameManager field declaration with additional getter:
```java
private static final GameManager gameManager = new GameManager(this, myGameType);

public static GameManager getGameManager() {
    return gameManager;
}
```
> **Note:** GameManager constructor contains multiple overloads. This listing shows the use of just one of them.

GameManager mainly stores other, more percise and cathegorized tools. It is created to accumulate them in one class and also predefine some if not specified in constructor. That makes it more flexible and comofrtable to use.

Each of these tools will be described in this wiki.

## GameType class
### Info
GameState class is an abstract class used to create game states. The game state is the part of the game timeline, with specific duration expressed in time units. Those are of given length in milliseconds.

GameState object has predefined handler methods that are called on specific action:
* `onInit()` is called when the state is initialized
* `tick()` is called every time the time counter increases
* `onEnd()` is called when the state is terminated

> **Note:** This methods aren't declared abstract thus the override is optional. All three have empty bodies so do nothing.

There is also one other predefined method - `shouldEnd()`, which determines if the state should be terminated. It returns `false` by default.

### Usage
Best way to declare a game state is to make it a *public static final* field and assign it an object of anonymous subclass of GameState class.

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