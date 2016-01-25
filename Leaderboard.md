This endpoint returns the current leaderboard, which is made of the first 10 players in the rankings.

The endpoint is accessible at the following address: `http://wastedondestiny.com/api?leaderboard`

Parameters:
* fmt : Format the output for better readability

Response:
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
        "leaderboard": [
            {
                "displayName": "Policemam",
                "membershipId": "4611686018428591510",
                "membershipType": 2,
                "timePlayed": "21340815"
            },
            {
                "displayName": "crocadog70",
                "membershipId": "4611686018433394734",
                "membershipType": 2,
                "timePlayed": "19180156"
            },
            {
                "displayName": "PeppenServos LG",
                "membershipId": "4611686018432955826",
                "membershipType": 1,
                "timePlayed": "18759750"
            },
            {
                "displayName": "BaltimoreDude",
                "membershipId": "4611686018433228284",
                "membershipType": 2,
                "timePlayed": "18177494"
            },
            {
                "displayName": "Axanars",
                "membershipId": "4611686018434501453",
                "membershipType": 2,
                "timePlayed": "18094265"
            },
            {
                "displayName": "krazysneaks11",
                "membershipId": "4611686018428650492",
                "membershipType": 2,
                "timePlayed": "17606570"
            },
            {
                "displayName": "G-Money876",
                "membershipId": "4611686018429132821",
                "membershipType": 2,
                "timePlayed": "17379135"
            },
            {
                "displayName": "BrutalSphere06",
                "membershipId": "4611686018429933098",
                "membershipType": 1,
                "timePlayed": "16658191"
            },
            {
                "displayName": "Big_Meanie",
                "membershipId": "4611686018429492095",
                "membershipType": 2,
                "timePlayed": "16636277"
            },
            {
                "displayName": "MARK BRYAN 0369",
                "membershipId": "4611686018443864054",
                "membershipType": 1,
                "timePlayed": "16152639"
            }
        ],
        "totalPlayers": "277288"
    },
    "Info": {
        "Status": "Success",
        "Message": "Leaderboard loaded successfully",
        "LoadTime": 0.4165,
        "CacheTime": "Mon, 25 Jan 2016 09:48:18 -0600",
        "ApiVersion": 1.7
    }
}
```