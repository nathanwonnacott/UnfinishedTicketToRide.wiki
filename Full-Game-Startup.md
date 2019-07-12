# Selecting players
Once the map file has been loaded, the next step to begin the game is to select the number and types of players. You will need to create a `Map<String, Player>` to pass to the `GameController` where the keys are player names and the values are the instances of the `Player` interface that will be playing.

You can take some liberty in deciding how to allow the user to select the number and types of players to play. The only requirements are that it must:
* Allow the user to select the number of players (must allow 2-6 players)
* Allow the user to select the type of each player
* Define a unique name for each player (could either be chosen by the user, or chosen automatically (such as "Player 1", "Player 2", etc.)
* All of this must be done through a graphical interface.

Note that at this point in the development process, the only implementation of `Player` is `RandomAI`, yet you need to provide the capability to choose between multiple player types. I recommend that you create one or more implementations of `Player` at this point in the task, so that you can test out choosing between different player types. Your implementation(s) do not have to actually do anything in each of the overridden methods at this point. They can just be stubs. I also recommend that you try to implement this in such a way that it is easy to add new player types down the road, since that will make it easier to try out different AI implementations.

# Starting Game Controller
Once the map of players is created, then you'll need to instantiate the `GameController` class with the initial game state and that new map. The `GameState` can simply be initialized with the `GameDefinition` that you loaded in the previous milestone. After instantiating the `GameController' class, then you'll just call `GameController.runGame()` (which at this point doesn't actually do anything).

This step is fairly simple, but there is one little trick to it. It is bad practice to run long-running methods in the thread used for events/action listeners. The `TicketToRideController.createNewGame()` method will be running in such a thread, so you'll want to run the `GameController.runGame()` method in a new thread. You may or may not want to instantiate the `GameController` in that new thread as well.

# Initializing Players
TODO
