# Selecting players
Once the map file has been loaded, the next step to begin the game is to select the number and types of players. You will need to create a `Map<String, Player>` to pass to the `GameController` where the keys are player names and the values are the instances of the `Player` interface that will be playing.

You can take some liberty in deciding how to allow the user to select the number and types of players to play. The only requirements are that it must:
* Allow the user to select the number of players (must allow 2-6 players)
* Allow the user to select the type of each player
* Define a unique name for each player (could either be chosen by the user, or chosen automatically (such as "Player 1", "Player 2", etc.)
* All of this must be done through a graphical interface.

Note that at this point in the development process, the only implementation of `Player` is `RandomAI`, yet you need to provide the capability to choose between multiple player types. I recommend that you create one or more implementations of `Player` at this point in the task, so that you can test out choosing between different player types. Your implementation(s) do not have to actually do anything in each of the overridden methods at this point. They can just be stubs. I also recommend that you try to implement this in such a way that it is easy to add new player types down the road, since that will make it easier to try out different AI implementations.

# Starting Game Controller
Once the map of players is created, then you'll need to instantiate the `GameController` class with the initial game state and that new map. The `GameState` can simply be initialized with the `GameDefinition` that you loaded in the previous milestone. After instantiating the `GameController` class, then you'll just call `GameController.runGame()` (which at this point doesn't actually do anything).

This step is fairly simple, but there is one little trick to it. It is bad practice to run long-running methods in the thread used for events/action listeners. The `TicketToRideController.createNewGame()` method will be running in such a thread, so you'll want to run the `GameController.runGame()` method in a new thread. You may or may not want to instantiate the `GameController` in that new thread as well.

# Implement remaining data structures in `GameState`
Complete the stubbed methods in the `GameState` object (they will be needed in the [Initializing Players](#initializing-players) section). Each method is commented, so just follow the comments.

# Initializing Players
Player implementations must have a no argument constructor. I recommend that you make the constructor do very little (or perhaps nothing). After instantiating a player, however, there are a few more methods that must be called on it prior to starting the game. You may choose to finish the player initialization inside the `GameController` class, in `TicketToRideController.createNewGame()`, or anywhere else, as long as it is complete prior to the first player's move.

The following methods must be called with the appropriate arguments in order to complete the player's initialization:
* `Player.initialize()` (this method must be called first)
* `Player.setTransportationCardsMapView()`
* `Player.setDestinationCardsView()`
* `Player.setNumberOfTrainsRemainingView()`
* `Player.setFaceUpTransportationCardsView()`
* `Player.setTransportationCardsMapView()`

Each of these methods is documented in the `Player` class javadoc comments. Note that the purpose of each of the methods that sets a "view" is to give the player visibility into the state of the game without giving the player the ability to actually change the state of the game (other than via executing valid moves with the `Mover` object which will be introduced in the next milestone).

All of the views must be read-only so that the player cannot cheat and modify them manually. To do this, you should use the "unmodifiable" observable collections found in the java `FXCollections` class. These methods create an unmodifiable wrapper collection around an existing collection. Any code that has a reference to the unmodifiable collection cannot modify it (any attempts to will throw an exception), however any code that has a reference to the original collection wrapped inside, can make modifications and the changes will be reflected in the unmodifiable version.

