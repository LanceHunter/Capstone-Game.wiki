## /pregame
**/pregame/setup**  
* What does this do? Create a brand new game object in Firebase with a unique ID.
* Send: POST request to this URL with no body.
* Receive: JSON with the new game ID, confirming that the game object is now in Firebase and ready to go...  
`{`  
`  "gameID" : "game1234"`  
`}`  

**/pregame/joingame**
* What does this do? Adds a player to a game that has been set up.
* Send: PUT request to this URL, with a body that contains a valid game ID and the player's ID in JSON format  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "John"`  
`}`  
* Receive: 200 status if player was added successfully. Error message if player has already joined or if the game ID is invalid.

**/pregame/startgame**
* What does this do? Ends the "setup" phase where new players can join and into the continent selection phase of game.
* Send: POST request to this URL, with a body that contains the valid gameID.  
`{`  
`  "gameID" : "game1234"`  
`}`  
* Receive: JSON array of the player IDs for that game.  
`[`  
`  "John",`  
`  "Tom",`  
`  "Toni"`  
`]`  

**/pregame/continentselect**
* What does this do? Assigns a continent to a player for the game.
* Send: POST request to this URL, with a JSON body that contains the gameID, playerID, and continent.  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "Toni",`  
`  "continent" : "northAmerica"`  
`}`  
* Receive: A 200 if it worked. An error message if gameID is invalid or if continent is already assigned.

**/pregame/beginpeace**
* What does this do? Tells the server/game object that continent selection is over and that the game has moved to the "Peacetime" phase.
* Send: POST request to this URL, with a JSON body that contains the gameID.  
`{`  
`  "gameID" : "game1234"`  
`}`  
* Receive: A 200 of it worked. An error message if the gameID is invalid. (Also, the players will now see that their yearly budgets have been allocated in the game object.)

## /peacetime

Coming soon.

## /war

Coming soon.