This page will walk through setting up a new Astra project and explain what various fields do.

> [!IMPORTANT]  
> Cobalt Users: I recommend filling out your Cobalt directly in the settings menu first. See https://github.com/thane98/Astra/wiki/Settings#cobalt-path

### Name
The name of the project. When creating a Cobalt folder automatically, this will be the name of the folder as well.

### ROM Source
Where Astra should find your game's data. There are two options: Directory or Network.

#### Directory (Recommended)
Read files from a directory / folder on your PC.

1. First, extract your game's data to a folder on your PC. You can do this through Ryujinx (right click on the game in the menu) or various Switch dumping tools.
1. Enter the path to the data folder in the `Extracted ROMFS Data Folder` field. This should be the root of your game dump which contains folders like "StreamingAssets", "boot.config", "data.unity3d", etc.

#### Network (Experimental)
Read files from a running copy of Engage using a Cobalt plugin. See [the feature page](https://github.com/thane98/Astra/wiki/Networked-Project-Support#creating-a-networked-project) for instructions on setting this up.

### Output Mode
How Astra should output modified files.

#### Cobalt (Recommended)
Save everything in a Cobalt-compatible format. I recommend filling out your Cobalt path in the settings menu first: https://github.com/thane98/Astra/wiki/Settings#cobalt-path

##### New Cobalt Project
If your [Cobalt path](https://github.com/thane98/Astra/wiki/Settings#cobalt-path) has been configured, you can check this box to automatically set up your mod's folders for you. It will also set up a file for MSBT edits.

##### Mod Path
Only shown if `New Cobalt Project` is unchecked. Use this to manually provide a path to the Cobalt mod you want to edit. Example: `{SD card root}\engage\mods\{your mod name here}`

##### Install Cobalt Plugin
Only shown for projects using a `Network` ROM source. Will automatically install the Cobalt plugin required for this source.

##### Output MSBT
A target file in your mod's `patches/msbt/message` folder where Astra should put all text edits.

#### LayeredFS Only
Save everything in bundles to a directory provided by you.

##### Output Path
Path to the directory where Astra should save all edited bundles.

### Region
The region that Astra should use for loading and editing text data.

### Language
The language (under the selected region) that Astra should use for loading and editing text data.