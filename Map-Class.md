# Map Classes
The Map Class functions with interactions between the Bubble Class and a new Class created called CampusMap.

## Bubble Data
id;

x_lb;

x_ub;

y_lb;

y_ub;

List;

## Functions
 init_bubble(); //initializes bubble

 addPlayer(); //adds Player to our `List`

 removePlayer(); // remove Player to our `List`

 inBubble(); // checks if the Player is in the `Bubble`

 returnPlayers(); // at the moment returns the `Player` list in the `Bubble`. Will hopefully only display username


#CampusMap Data
MapOfCampus: Map<string, Bubble>;
display: Bubble; 

## Functions
addToMap(Bubble) // A setter to make it so that Bubbles can be added to the `MapOfCampus`
playerInBubble(Player) //This will be the function to call to check if a player is in a Bubble within our list of Bubbles
checkBubble(Bubble) // This is called in the `forEach` iterator in `PlayerInBubble`

## Notes
The id is a string for the name of the Bubble to be found and noted. 

We are using upper and lower bounds so that the player's location can be compared to these bounds. 

More Bubbles will be added to the CampusMap.

*The CampusMap has a function inside to set the Bubble the player is in as `display` hopefully this will make things simpler for seeing your bubble and snapshots*

