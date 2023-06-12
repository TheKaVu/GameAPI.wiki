## Game state logic
Game state is the part of the game timeline, with specific duration expressed in time units. It is represented by `GameState` object. Game states are used to split the game into smaller parts to make game control more flexible.

Every game state has several properties specified while invoking a constructor:
* `name` - name of the state, mainly for display
* `duration` - this is the number of periods the state lasts
* `period` - length of each period expressed in milliseconds
* `reverseTimer` - deterimnes if the game state timer shall count up from 0 or count down to 0

Lets declare an example state called `WAITING_FOR_PLAYERS`:

```java
public static final GameState MY_STATE = new GameState("My state", 15, 1000, false) {
    @Override
    public void onInit() {
        
    }

    @Override
    public void tick() {
        
    }

    @Override
    public void onEnd() {
        
    }
}
```

> **Note:** This object is declared as final field of an anonymous subclass of `GameState`. It is recommended to do so, in case there is a need for special functionality.

As can be seen, declaration above contains empty overrides of some methods provided by `GameState` class, although they aren't abstract thus their declaration is optional.

Those are predefined handler methods that are called on specific action:
* `onInit()` is called when the state is initialized
* `tick()` is called every time the time counter increases
* `onEnd()` is called when the state is terminated
* `shouldEnd()` is called when `tick()` method and determines if the state should be terminated; returns _false_ by default

This code implements some example functionality to previously declated state

## GameStateTimer
GameStateTimer class is one of the key class for creating a game engine. It is a special timer that operates on GameState objects and gives ability to split the one game timeline into separate parts (game states) that differ from each other by the name, duration and happening events. That allows the user to precisely define what and when should happen in the game and control the timeline.

The timer has two counting types:
* normal counting - the timer counts from 0 to current state duration
* counting back - the timer counts back from current state duration back to 0

The counting type is determined by the `GameState.doesReverseTimer()` function called for the current state. Therefore, counting may be different for each state.

## Usage
### Initialization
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
Game control happens by using GameStateTimer dedicated functions:
* `.initialize` - initializes specified GameState object
* `.terminate` - terminates the current GameState and runs next from schedule if specified
* `.pause` - pauses the timer if running
* `.resume` - resumes the timer if paused
* `.prompt` - if running, instantly executes common timer cycle iteration: checks for ending the state and calls `GameState.tick()` function but **does not** count up a time

> **Note:** If timer runs no state (ex. if it was terminated) it runs the `GameState.EMPTY` state which does nothing. Timer cannot hold the _null_ value for a state!

# ConditionalListener
## Info
ConditionalListener adds a condition gate for the listener. The event will only be passed down to the handled listener if the condition is met.

## Usage
ConditionalListener object is created using a constructor that accepts 2 arguments: a `Listener` to handle and `BooleanSupplier` or `Predicate<Event>` as a condition. The handled listener is registered using `ConditionalListener.register(Plugin)` function.

Declaring custom listener with static condition function:
```java
import org.bukkit.event.Event;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerPickupItemEvent;

public class PlayerPickupItemListener implements Listener {

    @EventHandler
    public void onPlayerPickupItem(PlayerPickupItemEvent event) {
        System.out.println(event.getPlayer().getDisplayName() + " picked up a stack of items");
    }

    public static boolean condition(Event event) {
        if(event instanceof PlayerPickupItemEvent) {
            return ((PlayerPickupItemEvent) event).getItem().getItemStack().getAmount() == 64;
        }
        return false;
    }
}
```
Creating associated ConditionalListener object
```java
ConditionalListener cl = new ConditionalListener(new PlayerPickupItemListener(), PlayerPickupItemListener::condition);
cl.register(this); // PlayerPickupItemListener listener registration using this plugin
```