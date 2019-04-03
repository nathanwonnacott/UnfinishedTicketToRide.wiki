# Overview
The main ticket to ride game has a map of several destinations in the United States. However, there have been multiple subsequent releases that use other geographic locations. Since this is a computer game, we really should be able to make it work for any conceivable map. When you initially open the ticket to ride program, you won't see any map at all. Then you can go to `File`->`New Game` to begin a game with a specified map.

When you select the `New Game` option, it calls the `createNewGame()` method in the [`TicketToRideController`](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/unimplemented/TicketToRide/src/tickettoride/ui/TicketToRideController.java) class and sets the `game` property to a new `GameState` object.

# Current implementation
The `createNewGame()` method creates a hard coded implementation of `GameState` that contains a few bogus cities. You can basically throw that whole implementation away since it was just created to show a view cities in order to test some drawing code.

# Required implementation
Your task is to modify the `createNewGame()` method so that it shows the user a file chooser dialog that allows them to select a game definition file. Once they select a file, it should load the file and create a `GameState` object that reflects the data contained in the file.

# File format
I think that you should be able to understand the file format by examining the [default file](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/unimplemented/TicketToRide/resources/gameDefinitions/default.json) and examining the comments in [`GameDefinition`](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/unimplemented/TicketToRide/src/tickettoride/model/GameDefinition.java) and [`MapData`](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/unimplemented/TicketToRide/src/tickettoride/model/MapData.java). If you have any questions, please reach out to me.

# Exception handling
Your code should not write any file loading exceptions to `stderr`, but rather should show a dialog to the user that indicates the cause of the error. This is required for any type of issue that results in a `GameDefinition` object not being created. The exception message must indicate what exactly caused the error (for example that the file was not found or that a connection was defined that specified destination that wasn't defined).

