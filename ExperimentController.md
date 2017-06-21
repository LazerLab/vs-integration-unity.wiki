# Abstract
The [`ExperimentController`](https://github.com/LazerLab/vs-integration-unity/blob/master/Assets/Scripts/VolunteerScience/ExperimentControl/ExperimentController.cs) is a class within the [Unity API](Unity-API) which is used to modify the state of the experiment and modify/retrieve player information found in every Volunteer Science experiment. 

# Public Functions
***
`public void Initialize()`

Called by Volunteer Science as soon as both the `initialize()` call has been made from the Volunteer Science host, and the Unity player has fully loaded.
***
`public void SubscribeToInitialize(Action callback)`

Subscribes actions to run in response to the `initialize()` call from Volunteer Science.
***
`public void UnsubscribeFromInitialize(Action callback)`

Unsubscribes actions from running in response to the `initialize()` call from Volunteer Science.
***
`public void CompleteExperiment();`

A call to indicate to the Volunteer Science platform the experiment is complete.
***
`public IntFetchAction GetRound(Action<int> callback)`

Fetches the current round number from Volunteer Science (asynchronously)
***
`public IntFetchAction GetSeed(Action<int> callback)`

Fetches a random integer from Volunteer Science (asynchronously)