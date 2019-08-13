# Overview
This repository contains an unfinished implementation of the board game [Ticket to Ride](https://en.wikipedia.org/wiki/Ticket_to_Ride_(board_game)) for honors students in CIS 113 at Antelope Valley College.
Students will have to complete the game in order to receive credit.

# Requirements
Most of the GUI work for the game is already done (or rather will be done by the time this is due 😁). However, the student will need to add a few GUI components, implement some game control logic, load the game definition file, implement a human player, and implement an AI player.

The source files will document which files can/should be changed by the user and which ones should remain unchanged. There are a few interface files that must be unchanged. If they are changed, then we will not be able to compare the student's AI player against the random AI player or against other student AI players.

The AI player does not have to be particularly good, but it does have to be able to beat the instructor-created AI player called `RandomMoveAiPlayer` (not yet implemented). The name pretty well describes how intelligent that one will be... To determine if the student's AI player is better than the `RandomMoveAiPlayer`, I'll have each student's player play against the random one for 100 games. If it wins more than 80 games, then it will be considered successful. The AI player only has to work for the [default game definition](https://github.com/nathanwonnacott/UnfinishedTicketToRide/blob/unimplemented/TicketToRide/resources/gameDefinitions/default.json).

All of these requirements will be broken down into more detailed [milestones](#Milestones) to be completed throughout the year.

# Project Workflow

The workflow for this project may turn out to be somewhat complicated because I will continue updating the partial implementation while students are working on their implementations. This will simulate working in a team environment. One difference between this workflow and a typical team workflow, however, is that you'll be merging my changes into your code, but I wont be merging your changes into mine. In a real world team, everyone would be regularly merging each other's changes into one master branch. We can't really do that with this project though because there will be multiple students that will each have their own implementation. This could potentially lead to some more difficult merging issues as the student branches and my branch diverge over time. If you run into difficulties merging in some of my changes, let me know and I'll help you out.

## Git/Github
[Git](https://git-scm.com/) is a version control/collaboration tool that, among other things, will allow you to periodically merge my changes into your source code so you can work on your implementation while I am still making improvements to the code base. I'm not going to try to explain all of the details of git in this wiki, but if you do a little research, you should be able to learn most of what you need on your own.

Github is a website that lets users host and view git repositories. While it would be possible to complete this assignment without a github account, I highly recommend that you create an account (they're free) so that you can make your own "fork" of this repository to keep track of your work. It will make it much easier to fetch updates if you create your own account.

The [gitting started](Gitting-Started) milestone page will describe my recommended approach to using git/github for this project.

# Milestones
 1. ["gitting" started](Gitting-Started)
 2. [Loading the game definitions](Loading-Game-Definition)
 3. [Full game startup](Full-Game-Startup)
 4. Mover implementation - TODO
 5. Game Controller - TODO
 6. Human Player moving - TODO
 7. Begin AI Player - TODO
 8. Scoring the game - TODO
 9. Finish AI Player - TODO