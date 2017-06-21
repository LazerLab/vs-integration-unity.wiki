# Usage
You can import all of the scripts within the Unity API by downloading and importing the latest `.unitypackage` file on the [Releases](https://github.com/LazerLab/vs-integration-unity/releases) page. Once downloaded, you can import the package into Unity from the top menus: `Assets ==> Import Package ==> Custom Package... ==> [select the downloaded .unitypackgage file]`. You can utilize the scripts available in the API by adding the namespace with the `using` directive at the top of your script:
`using VolunteerScience;`

# Requirements
The Volunteer Science Unity API is written in C#. Therefore, you'll need to create C# scripts to utilize. The API does **not** support UnityScript (a JavaScript variant) or Boo (a deprecated language within the Unity platform).

# Classes
The Unity API is currently made up of four primary classes:
- **[ExperimentController](ExperimentController)**
- **[VariableFetcher](VariableFetcher)**
- **[DataCollector](DataCollector)**
- **[PlayerController](PlayerController)**

Each of these classes provides access to different functions within the [Volunteer Science API](https://volunteerscience.com/docs/api.html). **Note**: Not all functions in the JavaScript API are supported within the Unity API.