> [!CAUTION]
> This is an experimental feature. Expect issues, particularly if you run it on Switch.

Networked projects use a Cobalt plugin to read files directly from a running Engage game. You must keep the game running while using Astra, but in return you do not have to extract all files from the game ROM.

### One Time Setup
You must install Astra's Cobalt plugin to use this feature. This can be done automatically or manually.

#### Automatic Installation
Fill out the `Cobalt Path` field in the settings menu: https://github.com/thane98/Astra/wiki/Settings#cobalt-path

While creating a networked project, ensure that the `Install Cobalt Plugin` box is checked.

#### Manual Installation
1. Download the plugin NRO from the latest release at https://github.com/thane98/astra-cobalt-plugin/releases
1. Navigate to your Cobalt `mods` directory in your favorite file explorer.
1. Create a directory called `astra-cobalt-plugin` in the mods directory.
1. Put the plugin NRO in the `astra-cobalt-plugin` directory.

### Creating a Networked Project
1. Select `Networked` as the `ROM Source` when creating a new project.
1. Fill in the `IP and Port` field:
    - **Emulators**: Set this to `127.0.0.1:7878`
    - **Switch**: Get the IP address of your Switch from the Internet section of the System app. Input `{Switch IP address}:7878` in the field.
1. Optionally, check the `Install Cobalt Plugin` box to automatically install the Cobalt plugin.
1. Fill out remaining fields and save.

### Usage
1. Always start your game **with the Cobalt plugin installed** before attempting to open your project.
1. With the game running, open your project.
1. Make edits in Astra. You must keep the game running while you do this.

### Known Issues
#### Ryujinx
The emulator will not close properly. Go to the terminal window used by Ryujinx and press `Ctrl + C` to close it instead.

#### Switch
File reads can randomly fail, preventing projects from loading. This is still being researched. No workarounds exist at this time.