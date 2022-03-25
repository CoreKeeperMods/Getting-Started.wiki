# How do I view the game's assets in unity?


This page provides a way to get a glimpse of the assets used in the game and even load them into Unity!



## Step 1: AssetRipper

Download the latest version of AssetRipper from their GitHub repository at [https://github.com/AssetRipper/AssetRipper](https://github.com/AssetRipper/AssetRipper). The name is pretty descriptive of what it does. 

Extract the zipfile and open AssetRipper.exe.

Leave all the settings on default except for `Script Export Format` and `Script Content Level`, these should respectively be set to `Dll Export Without Renaming` and `Level 3`

Then drag and drop your game folder (The whole folder called `Core Keeper`) into AssetRipper. 

Wait until AssetRipper is done loading the game content and then click on `Export > Export all files` in the left upper corner. 

You should now have a folder with all the assets of the game.



## Step 2: Installing The right Unity version. 

Install Unity version `2020.3.25f1` from the Unity Download Archive: [https://unity3d.com/get-unity/download/archive](https://unity3d.com/get-unity/download/archive). 

Go through the standard Unity installation and wait until it's done. 



## Step 3: Opening the project. 

Open the Unity hub and select the folder you created when exporting the AssetRipper files. 

Open the project with Unity version `2020.3.25f1` and wait for it to load. This can take a while. 

If Unity asks to upgrade the project files or update to a newer version click on yes and if it asks you to go in safe mode click on ignore. 



## Step 4: Profit

You should now be able to see the assets in the Unity editor.

Enjoy and make some cool stuff.


