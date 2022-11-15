# Introduction

This is a very basic class that will just store basic game settings for game start conditions. It will be added in with Game Timer in order to be able to create settings for the game.

# Game Settings

## Data

scheduledEnd: boolean [Default: true] //if the game ends at an end time\
wipeOutNeeded: boolean [Default: true] //if true, game ends when all civilians are dead. Otherwise ends when killers have majority\
startSafe: boolean [Default: true] //have a safe zone up until the game cycle starts

civKillerRatio: number (decimal) [Default: 0.2]\
minPlayers: number (int) [Default 5] //Cannot be lower than 5

gameLength: number (minutes) [Default: 1 week]\
dayCycle: number (minutes) [Default: 24 hours] //Cannot be more than 1/6 of gameLength \
safeLength: number (minutes) [Default:  1/3 of dayCycle] //Cannot be longer than 1/2 of dayCycle \
voteLength: number (minutes) [Default: 1 hour] //Cannot be longer than safeLength

//both of these are for scheduling and will be based on local time\
cycleStartTime: number (minutes after local midnight) [Default: 4 AM]\
voteTime: number (minutes after local midnight) [Default: 8 PM] //the minute after game start

//daily kills allowed\
maxSoloKill: int [Default: 1]\
maxGlobalKill: int [Default: undefined]

## Methods

none at the moment

# Explanation

For the timer implementation, I will only be adding the rules related to 