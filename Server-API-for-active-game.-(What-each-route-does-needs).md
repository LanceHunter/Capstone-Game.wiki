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

**/pregame/cleanup**
* What does this do? Tells the server that you are done with this game and deletes the game instance from Firebase.
* Send: POST request to this URL, with a JSON body that contains the gameID.  
`{`  
`  "gameID" : "game1234"`  
`}`  
* Receive: A 200 of it worked. An error message if the gameID is invalid.



## /peacetime

**/peacetime/deploybomber**  
**/peacetime/deployicbm**  
**/peacetime/deploysub**  
* What do these do? Lets a player put forces on the "board". (All 3 behave the same, just affecting different types of forces)
* Send: PUT request to either of these routes, with a JSON body containing the gameID, playerID, location, and quantity. (The total amount player deployed must cost less than the player's remaining budget, and the location must be a valid location for player.)  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "Tom",`  
`  "quantity" : 1,`  
`  "location" : "australia"`  
`}`  
* Receive: A 200 if things worked properly. Data will be updated in the game instance on Firebase. An error message if the player has insufficient funds, if location isn't valid, or if game instance is not valid.


**/peacetime/declarebomber**  
**/peacetime/declareicbm**  
**/peacetime/declaresub**  
* What do these do? Lets a player declare one of their deployed forces so their existence is public knowledge. (All 3 behave the same, just affecting different types of forces)
* Send: PUT request to either of these routes, with a JSON body containing the gameID, playerID, location, and quantity. (The total amount player declares cannot be higher than the total amount of forces in that location.)  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "John",`  
`  "quantity" : 2,`  
`  "location" : "atlantic"`  
`}`  
* Receive: A 200 if things worked properly. Data will be updated in the game instance on Firebase. An error message if playerID, location, or game instance are not valid.

**/peacetime/disarmbomber**  
**/peacetime/disarmicbm**  
**/peacetime/disarmsub**  
* What do these do? Lets a player disarm their forces so they are removed from the board and game object. (All 3 behave the same, just affecting different types of forces)
* Send: PUT request to either of these routes, with a JSON body containing the gameID, playerID, location, and quantity. (Declared forces in that area will be reduced along with the total forces.)  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "Tom",`  
`  "quantity" : 1,`  
`  "location" : "southAmerica"`  
`}`  
* Receive: A 200 if things worked properly. Data will be updated in the game instance on Firebase. An error message if playerID, location, or game instance are not valid.

**/peacetime/spendrnd**  
* What does this do? Let players spend their budget to increase their Speed or Damage R&D levels.
* Send: PUT request to route with a JSON body containing gameID, playerID, quantity (integer), and type (must be the exact string "speed" or "damage")  
`{`  
`  "gameID" : "game3806",`  
`  "playerID" : "Toni",`  
`  "quantity" : 150,`  
`  "type" : "speed"`  
`}`  
* Receive: A 200 if things worked properly. Data will be updated in the game instance on Firebase. An error if quantity is more than current budget or gameID is invalid. Also, an error if "type" is not one of the two valid string options.

**/peacetime/yearcomplete**  
* What does this do? Lets a player tell the game that their year is complete (that they are done with their actions for that year). Then, if every other player has also marked their year as complete, it will begin the new year by refreshing everyone's budgets.
* Send: A POST request to route with a JSON body containing gameID and playerID.  
`{`  
`  "gameID" : "game1234",`  
`  "playerID" : "Tim"`  
`}`  
* Receive: A 200 if things worked properly. An error if gameID or playerID is invalid.

**/peacetime/declarewar**
* What does this to? Starts the WAR mode of the game.
* Send: A POST request to route with a JSON body containing the gameID.  
`{`  
`  "gameID" : "game1234",`  
`}`  
* Receive: A 200 is all is good.

## /war

**/war/shot**
* What does this do? Decrements the force type used for a shot and does damage to the target, reducing its HP.
* Send : PUT request to route with a JSON body containing gameID, launchID (location shot is coming from), targetID (location shot is going), and type (a string saying "bomber" or "icbm")  
`{`  
`  "gameID" : "game1234",`  
`  "launchID" : "asia",`  
`  "targetID" : "europe",`  
`  "type" : "bomber"`  
`}`  
* Receive: A 200 if things worked properly. An error if there are not enough of force type in launch location, if the type is not valid, or if the shot is outside the range.

**/war/subshot**
* What does this do? Decrements the force type used for a shot and does damage to the target, reducing its HP.
* Send : PUT request to route with a JSON body containing gameID, launchID (location shot is coming from), targetID (location shot is going), and shooterID (the playerID of the shooter)  
`{`  
`  "gameID" : "game1234",`  
`  "launchID" : "atlantic",`  
`  "targetID" : "europe",`  
`  "shooterID" : "John"`  
`}`  
* Receive: A 200 if things worked properly. An error if there are not enough subs in launch location, if the type is not valid, or if the shot is outside the range.