## GameManager
### Info
GameManager class is the center of this whole API. It collects almost all necessary tools for the full game management. It is fine to store GameManager object in a variable as shown below, although, it is more recomended to store it in a static final field instead. This is because of the concept of GameManager as a *one* and *permament* tool for controlling the whole game. Best practice is to declare it in main plugin class.

### Usage

GameManager mainly stores other, more percise and cathegorized tools. It is created to accumulate them in one class and also predefine some if not specified in constructor. That makes it more flexible and comofrtable to use.
GameManager field declaration with additional getter:
```java
private static final GameManager gameManager = new GameManager(this, myGameType);

public static GameManager getGameManager() {
    return gameManager;
}
```
> **Note:** GameManager constructor contains multiple overloads. This listing shows the use of just one of them.

## GameType
### Info
GameType class defines the basic properties of the game, such as name, minimum and maximum amount of players. It is stored in GameManager object and functions as a set of constant and dynamic data that is meaningful for the game flow. 

### Usage
GameType class itself stores most basic properties, which values are specified in the constructor. Although, there are 3 easy ways to add more properties:
1. Use `GameType.getProperties()` function to get properties where you can add new:
```java
GameType myGameType = new GameType("MyGame", "mygame", "mg", 4, 16);

myGameType.getPoperties().setProperty("property1", 6);
myGameType.getPoperties().setProperty("property2", 1.5);
```
2. Make a subclass of GameType class with additional fields: [*RECOMMENDED*]
```java
public class MyGameType extends GameType {
    // Fields
    private final int property1 = 6;
    private final int property2 = 1.5;
    
    public MyGameType() {
        super("MyGame", "mygame", "mg", 4, 16);
    }

    public int getProperty1() {
        return property1;
    }

    public int getProperty2() {
        return property2;
    }
}
```
3. Do both:
```java
public class MyGameType extends GameType {
    // Fields
    private final int property1 = 6;
    
    public MyGameType() {
        super("MyGame", "mygame", "mg", 4, 16);

        getPoperties().setProperty("property2", 1.5);
    }

    public int getProperty1() {
        return property1;
    }
}
```