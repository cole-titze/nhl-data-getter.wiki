# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to call the nhl's api and get all data needed to predict games. The main data returned is game specific information. Individual game and player statistics are returned and used to create a game objects in the database. The program also gets player information and stores a player score for the given year.

# Architecture Diagram
![Screenshot 2023-01-28 151133](https://user-images.githubusercontent.com/95884122/215291258-66af75bf-febf-4479-83d1-ae1faeeeb293.png)

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer calls to the data access layer to grab the predicted games and their outcomes. The business logic then calculates the log loss of each game, for each model, and stores this back in the database. The entities are the objects shared by the layers.