> The interface changed significantly in v1.11. [Click here for the older page](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Game-Profiles-(v1.10)).

"Game profiles" sound more fancy than they really are. They allow you to manage multiple game installations more easily and tailor settings to your needs.<br><br>

**Game profiles determine...**
* which *.ini files are edited,
* where mods are installed,
* and how the game is launched.
<br>

## How to switch profiles?
To edit or select a different profile, click on the game edition in the lower left corner:  
![https://i.imgur.com/hziXFgT.png](https://i.imgur.com/hziXFgT.png)

Then you'll see this:  
![https://i.imgur.com/AZXWWMi.png](https://i.imgur.com/AZXWWMi.png)

From here, you can click on a profile to select it.

After selecting it, you can edit or delete the profile.

## How to configure profiles?
Select a profile and click "Edit profile". Then you'll see this:  
![https://i.imgur.com/QPGwAlB.png](https://i.imgur.com/QPGwAlB.png)

This should be pretty self-explanatory.  
Click on `← Save profile and back to selection` at the top to save any changes and reload the tool.

However, if you check `☑ Show more options`, then...  
![https://i.imgur.com/ZiuakcZ.png](https://i.imgur.com/ZiuakcZ.png)

... you can tailor the profile to your needs. Here's a detailed explanation of every option:

- **Game edition:** This is basically a preset. It changes the icon that's displayed, the *.ini prefix, executable, and launch URL.
- **Game path:** Points to where the game is installed (same folder where the *.exe file is). Required if you want to start the *.exe or install mods.
- **Mods path:** Point to where the mods will be stored. Defaults to the game path. See also: [How to change where mods are stored?](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Mod-Manager-Guide#how-to-change-where-mods-are-stored)
- **Launch options:**
  - Launch via Steam / Xbox: This will start the game as if you click on "Play" in Steam or the Xbox App.
  - Run "Fallout76.exe" directly: This will start the game as if you double-click the Fallout76.exe. Doesn't work with the Xbox edition.
- **Advanced options:**
  - **\*.ini prefix:** Prefix of the *.ini files. Default would be "Fallout76" or "Project76".<br>The tool uses this to locate the *.ini files: "{prefix}.ini", "{prefix}Prefs.ini", and "{prefix}Custom.ini"
  - **\*.ini path:** The location at which the *.ini files are stored. Default is `%UserProfile%\Documents\My Games\Fallout 76`
  - **Executable:** The name of the executable. Default would be "Fallout76.exe" or "Project76_GamePass.exe".
  - **Parameters:** When you set the launch option to run the executable directly, it will pass these parameters to it. Default: Empty
  - **Launch URL:** When you set the launch option to use Steam / Xbox, it will open this link. Example: "steam://run/1151340"

Also, if the *.ini files don't already exist, then the tool will create them.