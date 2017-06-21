# Abstract
The [`DataCollector`](https://github.com/LazerLab/vs-integration-unity/blob/master/Assets/Scripts/VolunteerScience/DataCollection/DataCollector.cs) is a class within the [Unity API](Unity-Api) which is used to collect experiment data and send back to Volunteer Science using the Volunteer Science `submit` call.

# Public Functions
`public Experiment TrackExperiment(string instanceName)`

Creates a new experiment with the provided name. Uses the name as a lookup key.
***
`public Experiment GetExperiment(string name)`

Fetches the existing experiment if it exists. Creates a new experiment if not.
***
`public void SetActiveExperiment(string name)`

Sets the actively tracked experiment to the experiment of the matching name. Creates a new one if if it doesn't yet exist.
***

`public void AddDataRow(params object[] data)`

Adds another data row to the active experiment.
***
`public void SubmitLastDataRow()`

Submits a string of data to Volunteer Science, with each variable separated by a comma. This data samples the most recent input to `AddDataRow`
***

`public void SubmitData(string dataAsString)`

Submits the input `dataAsString` variable directly to Volunteer Science
***

`public void TimeEvent(string eventName)`

Starts a timer associated with the provided string.
***
`public double GetEventTimeSeconds(string eventName)`

Returns the time that has passed since the timer was begun in seconds. Returns `NaN` if the event does not exist in the timer system.
