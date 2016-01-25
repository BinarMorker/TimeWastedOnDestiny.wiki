This endpoint is the basic functionnality of the website. It returns all account-related data used on the website.

*Warning*: This endpoint is subject to a caching time of 1 hour. It means that every unique query can only return live data every hour. Each subsequential call will return the same data.

Parameters:
* console : The console ID for the account (1 for xbox, 2 for playstation)
* user : The username to search
* fmt : Format the output for better readability

Response:
* displayName : The display name of the account on Bungie.net
* playstation :
  * iconPath : The link to the last played characters icon on this account
  * membershipType : The console ID for this account (1 for xbox, 2 for playstation)
  * membershipId : The Bungie account ID of the player (console-binded)
  * displayName : The display name of the account on this console
  * characters :
    * total : Total number of characters on this account
    * deleted : Total number of deleted characters on this account
  * timePlayed : The total time played on this account (in seconds)
  * timeWasted : The time played on deleted characters on this account (in seconds)
  * lastPlayed : The date and time when this account was last seen online
  * leaderboardPosition : The position in the leaderboard
* xbox :
  * iconPath : The link to the last played characters icon on this account
  * membershipType : The console ID for this account (1 for xbox, 2 for playstation)
  * membershipId : The Bungie account ID of the player (console-binded)
  * displayName : The display name of the account on this console
  * characters :
    * total : Total number of characters on this account
    * deleted : Total number of deleted characters on this account
  * timePlayed : The total time played on this account (in seconds)
  * timeWasted : The time played on deleted characters on this account (in seconds)
  * lastPlayed : The date and time when this account was last seen online
  * leaderboardPosition : The position in the leaderboard
* totalTimePlayed : The total time played on this account (in seconds)
* totalTimeWasted : The time played on deleted characters on this account (in seconds)
* lastPlayed : The date and time when this account was last seen online
* newEntry : If the account has never been queried and saved in the database

* leaderboard :
  * displayName : The display name of the player
  * membershipId : The Bungie account ID of the player (console-binded)
  * membershipType : The console ID for this account (1 for xbox, 2 for playstation)
  * timePlayed : The total time played on this account (in seconds)
* totalPlayers : The number of players in the rankings (not only the ones shown in the leaderboard)

Response example:
```
{
    "Response": {
        "displayName": "BinarMorker",
        "playstation": {
            "iconPath": "\/common\/destiny_content\/icons\/2ab3f2d75026752a69b5598ddc9519fb.jpg",
            "membershipType": 2,
            "membershipId": "4611686018434621158",
            "displayName": "BinarMorker",
            "characters": {
                "total": 6,
                "deleted": 3
            },
            "timePlayed": 1793066,
            "timeWasted": 124231,
            "lastPlayed": "1453670354",
            "leaderboardPosition": "156275"
        },
        "totalTimePlayed": 1793066,
        "totalTimeWasted": 124231,
        "lastPlayed": "1453670354",
        "newEntry": false
    },
    "Info": {
        "Status": "Success",
        "Message": "Player found",
        "LoadTime": 2.6286,
        "CacheTime": "Mon, 25 Jan 2016 09:59:09 -0600",
        "ApiVersion": 1.7
    }
}
```