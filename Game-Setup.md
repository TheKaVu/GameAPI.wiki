## Game engine
To make plugin a game engine, the main class has to extend the `GameEngine`. It declares two abstract getters for two key objects for the game logic - `GameManager` and `GameType` object. Creating the plugin based on GameEngine class doesn't differ much from extending the well known `JavaPlugin` class provided by **Spigot API**, except for two additional getters. Those will be used to obtain GameManager and GameType at any time.

Custom game engine plugin class declaration:
```java
package me.kavu.test.mygameplugin;

import dev.kavu.gameapi.GameEngine;
import dev.kavu.gameapi.GameType;
import dev.kavu.gameapi.GameManager;

public final class MyGameEngine extends GameEngine {

    private final GameType myGame = new GameType("MyGame", "mygame", "mg", 4, 16);
    
    private final GameManager gameManager = new GameManager(this);

    @Override
    public GameType getGameType() {
        return myGame;
    }

    @Override
    public GameManager getGameManager() {
        return gameManager;
    }
}
```

## Game management
`GameManager` class collects almost all necessary tools for the full game management. It is fine to store GameManager object in a variable as shown below, although, it is more recomended to store it in a _final_ field instead. This is because of the concept of GameManager as a _one_ and _permament_ tool for controlling the whole game. Best practice is to declare it in main plugin class (extending `GameEngine`) and return by `GameEngnie.getGameManager()` function.

Game manager mainly stores other, more percise and cathegorized tools. It is created to accumulate them in one class and also predefine some if not specified in the constructor. Thus, it will be the source for other important game logic parts, as for ex.: `GameStateTimer` or `MapManager`.

Along side the game manager, game engine stores the `GameType` object. This class defines the basic properties of the game, such as name, minimum and maximum amount of players. It should be stored in GameEngine class. It functions as a set of constant and dynamic data that is meaningful for the game logic.

`GameType` object is created using its constructor where the basic data is passed in arguments.

```java
GameType myGame = new GameType("MyGame", "mygame", "mg", 4, 16);
```

Game type contains a set of properties that can be accessed using `getProperties()` method. `Properties` object is serializable thus its values can be stored ex. in a file or in database.

## Rules
Rules are properties that game considers as instructions to how to act in certain situations. `Rule` objects are generics of _enum_ types, which forces assigned values to be constant.

```java
Rule<MyEnum> myRule = new Rule<>("my_rule", MyEnum.STATE_1);
```

To store rules there is a `RuleSet` class. Its object can be stored in game manager. Moreover, it implements the `Collection` interface so can be iterated though using _foreach_ loop.

```java
RuleSet ruleSet = gameManager.getRuleSet();
ruleSet.add(myRule);

for(Rule<?> rule : ruleSet) {
    System.out.println(rule.getName());
}
```

`Rule` object can obtained from rule set by its name using `getRule()` method.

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