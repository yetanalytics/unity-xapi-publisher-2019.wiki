## How to install:

### Step 1: Download and extract

Download and extract this repository via the github download link.

![0_download](https://user-images.githubusercontent.com/3114263/205394142-226b4595-8cdd-4f0c-9728-5917fc37ac9c.png)
![1_extract](https://user-images.githubusercontent.com/3114263/205394159-97c93b82-d5c4-4a12-a908-fb7e3aa14311.png)

### Step 2: Open the Unity project

Open your Unity project. For the sake of example I made a blank project for demonstration purposes.

![2_unity](https://user-images.githubusercontent.com/3114263/205394893-e4632df5-7eb8-400a-9de8-cbf8f24c053c.png)

### Step 3: Add publisher as a dependency

Use the package manager to add the project as a dependency. Make sure to point the project at the extracted file from the zip folder. The `package.json` file will be in the root directory of the project file.
![3_package-manager_0](https://user-images.githubusercontent.com/3114263/205395410-b3e72f51-41fe-4a25-b7bf-e953e3708e70.png)
![3_package-manager_1](https://user-images.githubusercontent.com/3114263/205395414-be3390f8-83aa-4f40-ab7e-51b815e7eaef.png)
![3_package-manager_2](https://user-images.githubusercontent.com/3114263/205395428-fb78fa25-041b-4c44-a492-7c0d83f23d64.png)

### Step 4: Resolve API compatibility issue

If all is successful, you should see an error message that looks like this:
![4_unity-error](https://user-images.githubusercontent.com/3114263/205395608-d4555eea-6049-4499-bc86-a43d32f24c96.png)

To get rid of this error message, we need to change the API compatibility level to .NET 4.x like so:

![5_project-settings](https://user-images.githubusercontent.com/3114263/205395839-c54eaa04-180a-45f4-beff-4a1639f97b0c.png)
![6_api-compatibility-level](https://user-images.githubusercontent.com/3114263/205395856-5cb9e189-0517-4d8b-ae7b-e232e8483111.png)

Once this is done the error should disappear.

### Step 5: Copy the example integrations script into Assets directory

From the file explorer, copy the example integration script from the library directory into the Assets directory. This script is for example purposes only, and how this script is used will change depending on what you wish to keep track of in each individual application.

![7_example-script_0](https://user-images.githubusercontent.com/3114263/205396263-8148a434-d6ba-48e8-85fc-f247dba5db80.png)
![8_assets-directory](https://user-images.githubusercontent.com/3114263/205396337-ec73a6a7-2723-43db-b9e0-2b891aae8cdb.png)

### Step 6: Create an Emitter object in the scene

Now create a game object in your scene (in the example I call it xApiEmitter) and attach the example script you copied into your assets directory to this object. Fill in the LRS Url, LRS Key, and LRS Secret with the API credentials for your already setup LRS.

![11_set-creds](https://user-images.githubusercontent.com/3114263/205396768-288afbbe-0127-425d-9bee-32adf86290a3.png)

### Step 7: Setup PlayerPrefs

Create another blank object to setup the PlayerPrefs configuration for the application. I provide an example script below, but this will change depending on how any of this information is resolved within your applications.

```csharp
using System;
using UnityEngine;
​
public class PlayerPrefSetter : MonoBehaviour
{
    void Awake()
    {
        // set Account and homepage for a more anonymous and contained identity:
        PlayerPrefs.SetString("LRSAccountId", "123456789");
        PlayerPrefs.SetString("LRSHomepage", "https://www.yetanalytics.com");
​
        PlayerPrefs.SetString("LRSUsernameDisplay", "John Doe");
​
        // Game Identity Data
        PlayerPrefs.SetString("LRSGameId", "http://video.games/button-clicker");
        PlayerPrefs.SetString("LRSGameDisplay", "Button Clicker");
​
        // Session Identity Data
        PlayerPrefs.SetString("LRSSessionIdentifier", Guid.NewGuid().ToString());
        PlayerPrefs.Save();
    }
}
```

![10_set-player-prefs_0](https://user-images.githubusercontent.com/3114263/205397220-0d8446f7-ff29-4b67-9641-0d6596ac94b2.png)
![10_set-player-prefs_1](https://user-images.githubusercontent.com/3114263/205397706-50ff29d5-ff2a-495b-81f0-8577ac40369c.png)

### Step 8: Check things are up and running

Once everything is ready to go run the game. Upon start it should immediately fire a statement at whatever LRS you pointed at. You should see the following data in the debug log and also you can check the LRS for the statements that came through.

![12_success_0](https://user-images.githubusercontent.com/3114263/205398023-dcf7b234-735d-4f44-be7e-d6edc29a154b.png)
![12_success_1](https://user-images.githubusercontent.com/3114263/205398056-3d0326b5-77c8-4e9a-a48d-15502b142627.png)
