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