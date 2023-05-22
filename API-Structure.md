As you search through files you may realize that the API is devided into couple sections.

## .game
This package contains main tools to manage the game flow. Its main class is `GameManager.java`, which has a predefined subclass: `SimpleGameManager.java`. This is the tool you will always use when coding a game.

## .statistic
This package provides statistic system that lets you easily store and manage local player statistics. The root for all statistic is generic `Statistic.java` interface.

## .world
This package involves functionalities for manipulating the world and its particular areas.
