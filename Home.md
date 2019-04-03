# Overview
This repository contains an unfinished implementation of the board game [Ticket to Ride](https://en.wikipedia.org/wiki/Ticket_to_Ride_(board_game)) for honors students in CIS 113 at Antelope Valley College.
Students will have to complete the game in order to receive credit.

# Requirements
Most of the GUI work for the game is already done (or rather will be done by the time this is due 😁). However, the student will need to add a few GUI components, implement some game control logic, load the game definition file, implement a human player, and implement an AI player.

The source files will document which files can/should be changed by the user and which ones should remain unchanged. There are a few interface files that must be unchanged. If they are changed, then we will not be able to compare the student's AI player against the random AI player or against other student AI players.

The AI player does not have to be particularly good, but it does have to be able to beat the instructor-created AI player called `RandomMoveAiPlayer`. The name pretty well describes how intelligent that one will be... To determine if the student's AI player is better than the `RandomMoveAiPlayer`, I'll have each student's player play against the random one for 100 games. If it wins more than 50 games, then it will be considered successful. The AI player only has to work for the [default game definition](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/master/TicketToRide/resources/gameDefinitions/default.json).

All of these requirements will be broken down into more detailed [milestones](#Milestones) to be completed throughout the year.

# Using Git/Github
TODO

# Milestones
TODO