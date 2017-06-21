# Abstract
The [`VariableFetcher`](https://github.com/LazerLab/vs-integration-unity/blob/master/Assets/Scripts/VolunteerScience/Variables/VariableFetcher.cs) is a class within the [Unity API](Unity-API) which is used to retrieve data from the key-value store on the Volunteer Science platform: `variables`. These variables are specific to the experiment currently running. They are determined and customized by the creator of the experiment.

# Public Functions
***
`public VariableFetchAction GetValue(string key, Action<object> callback)`

Fetches a variable corresponding to the provided key on Volunteer Science (asynchronously)
***
`public StringFetchAction GetString(string key, Action<string> callback)`

Fetches a string corresponding to the provided key on Volunteer Science (asynchronously)
***
`public FloatFetchAction GetFloat(string key, Action<float> callback)`

Fetches a floating point number corresponding to the provided key on Volunteer Science (asynchronously)
***
`public IntFetchAction GetInt(string key, Action<int> callback)`

Fetches an integer corresponding to the provided key on Volunteer Science (asynchronously)
***
`public BoolFetchAction GetBool(string key, Action<bool> callback)`

Fetches a boolean corresponding to the provided key on Volunteer Science (asynchronously)
***
`public VariableListFetchAction GetValueList(string key, Action<string[]> callback)`

Fetches an array of strings corresponding to the provided key on Volunteer Science. Parses values separated by commas (asynchronously)
***
`public VariableListFetchAction GetConsumables(string consumableClass, string consumableSet, int amount, Action<string[]> callback)`

Fetches (asynchronously) a collection of consumables (system used by Volunteer Science to provide an even distribution of a collection of values) based on the provided class and set. The amount determines the size of the collection. 
***
`public void SetConsumables(string consumableClass, string consumableSet, string usedConsumable)`

Used to indicate consumables were used to the Volunteer Science platform (for its internal record keeping). `SetConsumables` must be called after `FetchConsumables` is called.
***
`public StringFetchAction GetMatrixValue(string matrix, int row, int column, Action<string> callback)`

Returns a value from a matrix on Volunteer Science (asynchronously). Expects the name of a matrix, plus the row and column position of the value.
***
`public FloatListFetchAction GetFloatList(string key, Action<float[]> callback)`

Fetches a list of floating point numbers (asynchronously), expects the numbers to be comma separated on Volunteer Science.
***
`public IntListFetchAction GetIntList(string key, Action<int[]> callback)`

Fetches a list of integers (asynchronously), expects the integers to be comma separated on Volunteer Science.
***
`public BoolListFetchAction GetBoolList(string key, Action<bool[]> callback)`

Fetches a list of booleans (asynchronously), expects the booleans to be comma separated on Volunteer Science
***
`public string FormatFetchCall(params string[] subKeys)`

Used to combine sub-arguments in the expected format for the Volunteer Science integration tool (joined by ':' characters)