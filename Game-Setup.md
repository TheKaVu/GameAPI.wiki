# GameEngine
## Info
GameEngine is an abstract subclass of JavaPlugin class provided by Spigot API. It declares two abstract getters for two key objects for the game logic: GameManager and GameType object. It gives an ability to create a consistency in every game engine plugin and easy access to the major data in each one of them.

## Usage
Creating the plugin based on GameEngine class doesn't differ much from extending the well known JavaPlugin class, except for two additional getters. Those will be used to obtain GameManager and GameType at any time.

Custom game engine plugin class declaration:
```java
import dev.kavu.gameapi.GameEngine;
import dev.kavu.gameapi.GameType;
import dev.kavu.gameapi.GameManager;

public final class MyGameEngine extends GameEngine {

    private final GameType gameType = new GameType("MyGame", "mygame", "mg", 4, 16);
    
    private final GameManager gameManager = new GameManager(this);

    @Override
    public GameType getGameType() {
        return gameType;
    }

    @Override
    public GameManager getGameManager() {
        return gameManager;
    }
}
```
> **Note:** GameManager constructor contains multiple overloads. This listing shows the use of just one of them.

# GameManager
## Info
GameManager class collects almost all necessary tools for the full game management. It is fine to store GameManager object in a variable as shown below, although, it is more recomended to store it in a _final_ field instead. This is because of the concept of GameManager as a _one_ and _permament_ tool for controlling the whole game. Best practice is to declare it in main plugin class (extending `GameEngine`) and return by `GameEngnie.getGameManager()` function.

## Usage
GameManager mainly stores other, more percise and cathegorized tools. It is created to accumulate them in one class and also predefine some if not specified in the constructor. Thus, it will be the source for other important game logic parts, as for ex.: `GameStateTimer` or `MapManager`.

# GameType
## Info
GameType class defines the basic properties of the game, such as name, minimum and maximum amount of players. It should be stored in GameEngine class. It functions as a set of constant and dynamic data that is meaningful for the game logic. 

## Usage
GameType class itself stores most basic properties, which values are specified in the constructor. Although, there are 3 easy ways to add more properties:
1. Use `GameType.getProperties()` function to get properties where you can add new:
```java
GameType myGameType = new GameType("MyGame", "mygame", "mg", 4, 16);

myGameType.getPoperties().setProperty("property1", 6);
myGameType.getPoperties().setProperty("property2", 1.5);
```
2. Make a subclass of GameType class with additional fields: [*RECOMMENDED*]
```java
import dev.kavu.gameapi.GameType;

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
import dev.kavu.gameapi.GameType;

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

# Rule
## Info
Rule is a generic of any enumeration type. It consists of name and the state of given enumeration. Main task of rule is to signify how the game should act in certain situations.

## Usage
Rule objects are declared using constructor which accepts the name and initial state.

Rule object declaration:
```java
Rule<Rule.Basic> myRule = new Rule<>("my_rule", Rule.Basic.ON);
```

# RuleSet
## Info
RuleSet is a HashSet of Rule objects, used to store them in one place. It has all HashSet features, but also one for getting Rule objects by passing the name.

## Usage
RuleSet is declared easily by no-args constructor:
```java
RuleSet rules = new RuleSet();
```

Adding elements functions as in regular HashSet. Obtaining rule object happens by `RuleSet.getRule(String)` function:
```java
// Adding rule to set
rules.add(myRule);
// Getting rule of "my_rule" name
myRule = rules.getRule("my_rule", Rule.Basic.class);
```

As the RuleSet is a subclass of Collection interface it can be iterated through using foreach loop:

```java
for(Rule<?> rule : rules) {
   System.out.println(rule.getState().toString());
}
```