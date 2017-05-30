# Abstract
This repository provides integration between [Unity WebGL builds](https://docs.unity3d.com/Manual/webgl-gettingstarted.html) (HTML5) and the [Volunteer Science platform](https://volunteerscience.com/). This is done through [message passing](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) between the player page (where the Unity game is hosted) and the host page (where the Volunteer Science application is running).

# Status
_Work in Progress_

# Components
The code within the integration is broken down into three primary components:
- **[Unity API](Unity-API)**: used within Unity projects to access Volunteer Science
- **[Unity Player Scripts](Unity-Player-Scripts)**: External JavaScript functions the API calls
- **[Volunteer Science Host Scripts](Volunteer-Science-Host-Scripts)**: JavaScript files to be uploaded to your Volunteer Science project which handle calls from the Player Scripts
# Dependencies
In order to properly utilize this project you'll need the [Unity Editor](https://unity3d.com/get-unity/download) installed (the API was created in version 5.5.0f3, so this version or later is recommended) and a [Volunteer Science Research Team](https://volunteerscience.com/researchers/).