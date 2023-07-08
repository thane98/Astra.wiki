FE: Engage uses lua scripts for various game logic. Astra does not embed its own script editor, but it provides convenience features so you can edit scripts in a different program without having to insert changes into the bundle manually.

When you open a script in Astra, it will extract a lua file to your LayeredFS directory (or use an existing one if present).

**Note that Astra will only remember to save scripts which you opened from it in the current session. If you close your project, restart Astra, etc. it will NOT bundle your script until you open it from the editor again.**

## Setup
1. Install a program that you want to use for editing lua scripts. I recommend [VSCode](https://code.visualstudio.com/).
1. In Astra, go to settings / preferences.
1. Under `Script Editor Program`, enter the path to your program's executable. Ex. `C:\Users\{username}\AppData\Local\Programs\Microsoft VS Code\Code.exe`
1. Under `Script Editor Command Args`, enter the arguments to open a new file from the command line. You can use the special variable `$FILE` to indicate the file path. For VSCode, this should be `-r $FILE`
1. Start using Astra!