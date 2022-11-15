# Introduction

This is a very basic class that will just store basic game settings for game start conditions. It will be added in with Game Timer in order to be able to create settings for the game.

# Game Settings

## Data

scheduledEnd: boolean [Default: true] //if the game ends at an end time
wipeOutNeeded: boolean [Default: true] //if true, game ends when all civilians are dead. Otherwise ends when killers have majority

civKillerRatio: number (decimal) [Default: 0.2]
minPlayers: num (int) [Default 5] //Cannot be lower than 5

gameLength: int (minutes) [Default: 1 week]\
dayCycle: int (minutes) [Default: 24 hours] //Cannot be more than 1/6 of gameLength \
safeLength: int (minutes) [Default:  1/3 of dayCycle] //Cannot be longer than 1/2 of dayCycle \
voteLength: int (minutes) [Default: 1 hour] //Cannot be longer than safeLength

//daily kills allowed\
maxSoloKill: int [Default: 1]\
maxGlobalKill: int [Default: undefined]\

## Methods

none at the moment

# Explanation

For the timer implementation, I will only be adding the rules related to 