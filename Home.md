# Overview
The premise of this program is to call the nhl's api and get all data needed to predict games. The main data returned is game specific information. Individual game and player statistics are returned and used to create a game objects in the database. The program also gets player information and stores a player score for the given year.

# Architecture Diagram
<img width="757" alt="image" src="https://user-images.githubusercontent.com/95884122/206826174-cc1b058e-4be3-4bd4-960f-e22b5dbd622e.png">

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer gets all of the data using the nhl data service. It then translates the responses into objects that get stored into the database using EF Core.