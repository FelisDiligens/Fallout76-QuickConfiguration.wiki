## Tool and *.ini files
### Does the tool read the *.ini files or does it overwrite them?
It reads the *.ini files on startup and sets all checkboxes, sliders, and stuff according to the values.
If it can't find a value, it will use it's default.

### How do I update the tool?
To update, just
* click on "Update now!"
* or download the latest *.zip file and extract it.

### How do I uninstall the tool?
If you used the setup, you can uninstall the tool under Windows Settings -> Apps -> Installed apps -> Fallout 76 Quick Configuration -> Three dots -> Uninstall

The tool saves it's settings and logfiles under `%LOCALAPPDATA%\Fallout 76 Quick Configuration` (That's usually: `C:\Users\<your name>\AppData\Local\Fallout 76 Quick Configuration`, see [How to find AppData on Windows](https://www.xda-developers.com/appdata/#how-to-find-appdata-on-windows)). It also creates backups under `%USERPROFILE%\Documents\My Games\Fallout 76\Backups` (here you can probably restore ini files if you're unhappy with the changes from the tool). If you use the uninstaller, you'll be asked if you want to remove these files.

As for mods, the mod manager adds a `Mods` and a `FrozenData` folder to the game's installation directory. You can remove those.
Any "enabled" mod with a `.ba2` archive will be added to the `Fallout76Custom.ini` file in `sResourceArchive2List=...` or `sResourceIndexFileList=...`. These archives are added to the games `Data` folder. You'll have to remove the mods manually from the `Data` folder and the ini file if you uninstalled the tool.

### Do translations for older versions work with newer versions of the tool?
Yes! However, new elements might not be translated.

### Where does the tool store it's config, log, and language files?
The tool stores it's `config.ini` and log files under `C:\Users\<your name>\AppData\Local\Fallout 76 Quick Configuration`  
You can access this folder by clicking "Explore" → "Tool configuration folder".  
The language files are stored in the `languages` sub-folder.

Mod files are stored in the game's directory under `Mods` and `FrozenData`.

## Mod manager
### Can I be banned for using mods?
This is the statement of Bethesda: [Bethesda Support Page](https://help.bethesda.net/app/answers/detail/a_id/44429/kw/mod)\
Apparently, nobody has been banned for using mods for now.

I personally use mods and Reshade and haven't been banned.

Just don't use any programs like Cheat Engine, as people have been already banned for this.
Keep in mind that this situation might change at any moment. There has been ban waves in the past (mostly people using exploits, though).

### Where is the Fallout76.exe located?
**For Steam, look under**
- `C:\Program Files (x86)\Steam\steamapps\common\Fallout76\`
- or `X:\SteamLibrary\steamapps\common\Fallout76\`

**For Microsoft Store / Xbox Game Pass, look under**
- `X:\XboxGames\Fallout 76\Content`  
- or `X:\Program Files\ModifiableWindowsApps\Fallout 76\`

_(X:\ being the drive you installed the game to)_

If you still can't find it, you can also open the folder via Steam:  
- Right-click the game and select "Properties".
- Under "Local files" you'll find the button "Browse local files".

[See screenshot](https://i.imgur.com/BfE4WLe.png)

### How to completely disable mods?
Check "Disable mods" and click on "Deploy". All mods will be removed.

### What happens to mods I've installed manually?
The tool won't touch these mods.\
If you want to manage them, you can import them: File > Import installed mods\
![Screenshot](https://i.imgur.com/qFKFRdn.png)

### Does the mod manager work with Vortex / Nexus Mod Manager?
The tool is designed to be used standalone. Using it in combination with Vortex or NMM might not work as well.\
You can import existing mods into the mod manager. See also: [What happens to mods I've installed manually?](#what-happens-to-mods-ive-installed-manually)

### Do I need Archive2?
No, it's included.

## 🐧 GNU/Linux support

### Installation on Linux

> ℹ️ I made a guide on how to setup the mod manager using Bottles: [Guide: Installation on Linux 🐧](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Guide:-Installation-on-Linux-%F0%9F%90%A7)

### Does this work with Linux and SteamOS, respectively? Is it possible to use this on the Steam Deck?

Yes, paritally, with Wine and Mono. However, some things don't work, such as the Play button or the auto-detection of the game's directory.

Generally, I think there are two good ways of setting it up: Either [as a "Non-Steam Game" through Proton](https://www.reddit.com/r/linux_gaming/comments/pvzn03/running_nonsteam_games_using_proton/) or with [Bottles](https://flathub.org/apps/details/com.usebottles.bottles).

#### How to configure the profile correctly?

There's a catch to this though. Since the tool will probably run in a separate [wine prefix](https://askubuntu.com/questions/956244/what-is-a-wineprefix), the auto-detection of the game's directory won't work and the path to your \*.ini files will be wrong.

You can change the game installation path and \*.ini path in the profile's advanced settings:  
Selected profile → Edit profile → ☑ Show more options → \*.ini path  
![](https://i.imgur.com/sYyXKfi.png)

The path to your game files may look somewhat like this:
```
Z:\home\user\.local\share\Steam\steamapps\common\Fallout 76\
```

The path to your \*.ini files may look somewhat like this:
```
Z:\home\user\.local\share\Steam\steamapps\compatdata\1151340\pfx\c_drive\Users\steam_user\Documents\My Games\Fallout 76\
```

(the `Z:\` drive is the root `/` directory in Wine)

### Will there be a native build for Linux?

**TL;DR:** Porting the tool to Linux would be a lot of work, so I probably won't be doing it any time soon.

#### Technical babble:

The tool is written with .NET Framework, Windows Forms, and makes calls to the Windows API.  
.NET Framework is Windows-only, so I'd have to port the program to .NET Core. But Windows Forms is not available in .NET Core, which means, I'd have to switch to another GUI toolkit, such as Qt. That would mean, I'd have to rewrite over half of my code base from scratch. I'd also have to rewrite all the functions that make calls to the Windows API to work cross-platform.

And once that's done, I'd have to test, compile, and distribute the tool on two platforms.

As you can see, that's a lot of work.