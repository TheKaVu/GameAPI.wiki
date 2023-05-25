GameType class
GameType class defines the basic properties of the game, such as name, minimum and maximum amount of players. Those are specified in the constructor. Although, there are 3 ways to add more properties to this:

Use GameType.getProperties() function to get properties where you can add new:
GameType myGameType = new GameType("MyGame", "mygame", "mg", 4, 16);

myGameType.getPoperties().setProperty("property1", 6);
myGameType.getPoperties().setProperty("property2", 1.5);
Make a subclass of GameType class with additional fields: [RECOMMENDED]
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
Do both:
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
GameManager class
GameManager class is the center of this whole API. It collects almost all necessary tools for the full game management. It is fine to store GameManager object in a variable as shown below, although, it is more recomended to store it in a static final field instead. This is because of the concept of GameManager as a one and permament tool for controlling the whole game. Best practice is to declare it in main plugin class.

GameManager field declaration with additional getter:

private static final GameManager gameManager = new GameManager(this, myGameType);

public static GameManager getGameManager() {
    return gameManager;
}
Note: GameManager constructor contains multiple overloads. This listing shows the use of just one of them.

GameManager mainly stores other, more percise and cathegorized tools. It is created to accumulate them in one class and also predefine some if not specified in constructor. That makes it more flexible and comofrtable to use.

Each of these tools will be described in this wiki.