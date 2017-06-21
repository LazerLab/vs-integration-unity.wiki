# Abstract
The [`PlayerController`](https://github.com/LazerLab/vs-integration-unity/blob/master/Assets/Scripts/VolunteerScience/PlayerController/PlayerController.cs) is a class within the [Unity API](Unity-API) which provides calls related to the players in the game

# Public Functions
***
`public IntFetchAction GetPlayerCount(Action<int> callback)`

A callback to get the number of players participating in this session of the experiment (asynchronously)
***
`public IntFetchAction GetMyID(Action<int> callback)`

A callback to get the player's unique integer ID (asynchronously)
***
`public void GetName(Action<string> callback)`

A callback to get the name of the current player (asynchronously)
***
`public StringFetchAction GetName(int playerID, Action<string> callback)`

A callback to get the name of a player by their ID (asynchronously)