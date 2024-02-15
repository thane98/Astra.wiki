**This wiki assumes you have already extracted data from your version of Engage. You can do this using Ryujinx, Yuzu, or various Switch dumping tools.**

Astra projects tell the editor where to find your mod's data. Currently, two types of projects are supported:
* **[Cobalt](https://github.com/Raytwo/Cobalt)**: Use Cobalt patches for game data and text data where supported. Use LayeredFS otherwise.
* **LayeredFS Only**: Edit and replace bundle files directly.

I recommend using Cobalt as this improves your mod's compatibility with other mods.

From the Astra home screen, click "New" to create a new project.

## Setup
* **Name**: Enter any name you want.
* **RomFS Path**: Click the "..." button to select a folder. This should be the root of your game dump which contains folders like "StreamingAssets", "boot.config", "data.unity3d", etc.
* **Output Mode**: The type of project.
    * **[Cobalt](https://github.com/Raytwo/Cobalt)**: Use Cobalt patches for game data and text data where supported. Use LayeredFS otherwise.
    * **LayeredFS Only**: Edit and replace bundle files directly.
* **Data Path**: Where to put your files. For LayeredFS Only this should be the root of the LayeredFS directory for Engage. For Cobalt, this should be `sd://engage/mods/{your mod name}/Data`.
* **(COBALT ONLY) Patch Path**: Your mod's Cobalt patch directory. This should be `sd://engage/mods/{your mod name}/patches`.
* **(OPTIONAL, COBALT ONLY) Output MSBT**: MSBT to use when Astra creates new text data entries (either an unbundled MSBT file or text output from [astra-msbt](https://github.com/thane98/astra-msbt)). If you use Cobalt's MSBT patching, Astra will detect available files and let you select one.
* Localization Options: Which localization of the game to use. The first drop down is region. The second drop down is language.