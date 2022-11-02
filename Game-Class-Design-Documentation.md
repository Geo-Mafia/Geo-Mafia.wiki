# Introduction

The game class will be storing all general information about the game, such as player list, game length, current game time, etc. It will be responsible for setting up a game and managing a game. By default, getters and setters will not be specified, so any data should be assumed to have them unless otherwise specified. All hash tables can be assumed to have an access, add, and remove function.

# Game Class

## Game

### Data

boolean gameActive;

Date currentGameTime;

Date endDate;

hashTable<Player id, player> players;

hashTable<snapshotID, snapshot> Snapshots;

hashTable<chatID, chat> chats;

Map gameMap;

### Constructors

Game(endDate, gameMap);

Game(playerList, endDate, gameMap);

### Functions

//activates the game, sets a random number of players to be serial killers and creates a general chat

startGame();

//sets game to inactive and handles all end conditions

endGame();

//Returns total civilians/SK base on true for civilian or false for serial killer

int getPlayerCount();

int countRole(boolean civilian);

int fractionRole(boolean civilian);

#### Notes

The game cannot be started without a minimum number of players