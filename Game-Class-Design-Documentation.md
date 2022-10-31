# Introduction

The game class will be storing all general information about the game, such as player list, game length, current game time, etc. It will be responsible for setting up a game and managing a game. By default, getters and setters will not be specified, so any data should be assumed to have them unless otherwise specified. All hash tables can be assumed to have an access, add, and remove function.

# Game Class

## Game

### Data

boolean gameActive();

Time currentGameTime;

Time gameLength;

hashTable<Player id, player> players;

hashTable<location, snapshot> Snapshots;

hashTable<chatID, chat> chats;

Map gameMap;

### Constructors

Game(gameLength);

Game(playerList, gameLength);

### Functions

startGame();

endGame();

#### Notes

The game cannot be started without a minimum number of players