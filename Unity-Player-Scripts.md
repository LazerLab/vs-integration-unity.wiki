# Overview
The Unity Player scripts are bundled with WebGL builds when building the `VolunteerScienceTemplate`. They are part of the [UnityPackage](https://docs.unity3d.com/Manual/AssetPackages.html) available for download and import from the [Releases](https://github.com/LazerLab/vs-integration-unity/releases) page of this repository.

# Usage
These scripts should be included in the `<head>` region of the `index.html` file within the WebGL build. These references should read:
```
<script src = "JS/vs-unity-globals.js"></script>
<script src = "JS/vs-unity-player.js"></script>
```
These tags should automatically be included with the `VolunteerScienceTemplate`.