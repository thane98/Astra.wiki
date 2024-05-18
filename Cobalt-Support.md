Astra supports editing a single [Cobalt](https://github.com/Raytwo/Cobalt) mod. This page outlines how Cobalt is supported for various file types.

### fe_assets_gamedata
1. Astra will attempt to read XML files from your Cobalt patches folder before reading the bundle from the game ROM.
1. During saving, Astra will save XML files to the patches folder.

This applies to all files that Astra touches in fe_assets_gamedata.

### fe_assets_message
Astra has two modes of support for MSBT / message files based.

#### "Common" MSBTs
MSBTs that are classified as "common" will be saved to the `msbt/message/{region dir}/{language dir}` path in your patches folder. "Common" MSBTs include:
1. All MSBTs you include in your Cobalt patches folder.
1. accessories
1. achieve
1. bondsring
1. cook
1. friendlist
1. friendlist_ex
1. gamedata
1. hub
1. hubcommon
1. hubcommon_p0
1. hubcommon_p1
1. hubcommon_p2
1. hubcommon_p3
1. item
1. job
1. maphistory
1. moviename
1. musicname
1. network
1. patch0
1. patch1
1. patch2
1. patch3
1. person
1. profilecard
1. skill
1. system
1. tutorial
1. tutorial_p0
1. tutorial_p1
1. tutorial_p2
1. tutorial_p3

#### Other MSBTs
All other MSBT files edited through the text editor will NOT be saved to your patches folder. Instead, they will be saved as a bundle in the Data folder of your mod.

### Lua Scripts
1. First, Astra will attempt to read scripts from your patches folder.
1. If that fails, Astra will attempt to read the lua script from your data folder. This is where Astra put unbundled scripts in older versions.
1. Finally, Astra will read the script directly from the bundle in the game ROM.
1. All scripts will be saved as text files in your `patches/scripts` folder.