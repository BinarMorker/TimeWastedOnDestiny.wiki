Welcome to the TimeWastedOnDestiny wiki!
----------------------------------------

This wiki will explain all the API endpoints and how you can use them to your advantage.

* [api?leaderboard](https://github.com/BinarMorker/TimeWastedOnDestiny/wiki/Leaderboard)
* [api?console&user](https://github.com/BinarMorker/TimeWastedOnDestiny/wiki/Console&User)

Every endpoint contains basic response data. Here they are:

* Response : The actual response data, which contain valuable information depending on the selected endpoint
* Info : 
  * Status : The connection status ("Success" for success, "Warning" for non-breaking error, "Error" for fatal error)
  * Message : An explanation of the status
  * LoadTime : The load time in seconds
  * CacheTime : The date and time at which the endpoint was queried (and possibly put in cache)
  * ApiVersion : The version of the API, for data validation

Response example:
```
{
    "Response": {},
    "Info": {
        "Status": "Success",
        "Message": "",
        "LoadTime": 2.6286,
        "CacheTime": "Mon, 25 Jan 2016 09:59:09 -0600",
        "ApiVersion": 1.7
    }
}
```