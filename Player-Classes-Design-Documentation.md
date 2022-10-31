# Introduction

This design documentation will lay out the classes we will be using, the major data stored in each, and the functions that will be set out. By default, getters and setters will not be specified, so any data should be assumed to have them unless otherwise specified.

# Classes

## Player

### Data

int userID;

string username;

coordinate location;


boolean alive;

#### Notes:

userID should be utilized by all player tracking functions. The username should only be for display during game.

### Functions

getKilled();

takeSnapshot();

openSnapshot();

list<playerIDs> seePeopleInBubble();

openChat(chat);

sendChatMessage(chat, message);

receiveChat(chat, message);

voteForExecution(player);

#### Notes

This is assuming the code for the UI will access the usernames from the game after given the player IDs to display them

## Civilian

For now, we have not identified any extra functions or data the civilian class needs, but we are leaving it here in case that changes. However, in current implementation it will mean nothing apart from separating them from serial killers.

## SerialKiller

### Data

int dailyKillCount;

int totalKillCount;

### Functions

killPlayer(playerID);