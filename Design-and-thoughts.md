## Structure

### Match
* id
* name (For simple display, player vs player)
* start_datetime (Match started)
* end_datetime (Match ended)
* starting_player_id (Added later, allow for random player to start)
* winner_score (Added later, simple ranking display)
* winner_player_id (The winning Player)
* display_score (Score for display)
* unique_identifier (A identifier linked to this game, used in Session to limit access)
* created_at
* updated_at

### Game
* id
* name (Just used for display, 1 - 10)
* number (Game number 1 - 10, sorting by number)
* match_id (Each Game has a Match)
* start_datetime (Game started)
* end_datetime (Game ended)
* created_at 
* updated_at

### Player
* id
* name (For display, two players in the same Match can't have the same name)
* unique_identifier (Used to allow for remote play)
* created_at 
* updated_at

### MatchPlayer
* Each Match contains several Players, and Players can belong to multiple Matches (not they do right now)

### GameRound
* id
* game_id  (each GameRound belongs to a Game)
* player_Id (each GameRound belongs to a Player)
* score
* name (For display, 1-3)
* number (GameRound number 1-3, sorting by number)
* type (0 = regular, 1 = spare, 2 = strike, 3 = violation (not used) 4 = no_action (for roll after strike)
* award_count (If roll is a Strike, keep track of awards that are awarded)
* created_at 
* updated_at (created_at and updated_at are used to check if GameRound has been played) 


## Thoughts

A Match consists of several Players (two in this case).
Each Match has several Games (10 in this case, each one representing a Frame).
Each Game have several GameRounds, normally 4 / Game (2 per Player), more in the last Game.

Games are sorted by number to play each 1-10.
GamesRounds are sorted by number and assigned to Player.
Array with key player_id (starting Player first) and GameRounds for current games as values, makes it simple too keep track of Player turns and played GameRounds.

Unique identifier for Game is used in session so only one Player can play.
The unique identifier for Player is for play head to head, but not access other matches currently played.

## Problems
* Needed to make sure GameRound was updated even when score is 0: set updated_at.
* Got the rules for the Game a bit wrong, was late :)
* Rewards are rewarded to rolls that have been done, added award_count to keep track of rewards given. 
* Issue when player two starts, need to keep track of this on the Match.
* Handle if GameRound should be skipped = "no_action" type.

Calculation would have been a bit easier with a more basic design.

