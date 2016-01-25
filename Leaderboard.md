This endpoint returns the current leaderboard, which is made of the first 10 players in the rankings.

Parameters:
* fmt : Format the output for better readability

Response:
* leaderboard :
  * displayName : The display name of the player
  * membershipId : The Bungie account ID of the player (console-binded)
  * membershipType : The console ID for this account (1 for xbox, 2 for playstation)
  * timePlayed : The total time played on this account (in seconds)
* totalPlayers : The number of players in the rankings (not only the ones shown in the leaderboard)