Hello there!

Understandably, many people are confused about the mod manager, so I made this guide.  
I know this guide looks long and boring, but I recommend taking the time and reading at least "The Basics" chapter.

## Table of Contents

<details>
<summary>Click to expand</summary>

- [The Basics](#the-basics)
  - [1. Before we start](#1-before-we-start)
  - [2. Import a mod](#2-import-a-mod)
  - [3. Configure a mod](#3-configure-a-mod)
    - [Mod types](#mod-types)
    - [Installation option: Bundled](#installation-option-bundled)
    - [Installation option: Separate archive](#installation-option-separate-archive)
    - [Installation option: Loose files](#installation-option-loose-files)
    - [Auto-detect installation options](#auto-detect-installation-options)
    - [Warnings](#warnings)
  - [4. Deploy mods](#4-deploy-mods)
- [How-Tos](#how-tos)
  - [How to get the pretty thumbnails in the side panel?](#how-to-get-the-pretty-thumbnails-in-the-side-panel)
  - [How to check for updates?](#how-to-check-for-updates)
  - [How to update a mod?](#how-to-update-a-mod)
  - [How to change where mods are stored?](#how-to-change-where-mods-are-stored)
- [More information](#more-information)
  - [Keyboard shortcuts](#keyboard-shortcuts)
  - [Side panel](#side-panel)
  - [Settings](#settings)
    - [Mod list styles](#mod-list-styles)
    - [Choosing a resource list](#choosing-a-resource-list)
    - [Editing the resource list](#editing-the-resource-list)

</details>

# The Basics

## 1. Before we start
Before you can use the mod manager, you first need to pick the game path, if you haven't already:

![GIF of editing a 'Game profile'](https://i.imgur.com/vzRVfzt.gif)  
Click on "Attempt auto-detect" or on "..." to pick the path manually.  
[Read more about profiles here.](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Game-Profiles)

If you have trouble finding the game location, see: [FAQ: Where is the Fallout76.exe located?](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Frequently-Asked-Questions-(FAQ)#where-is-the-fallout76exe-located)

<hr>

When you first start the mod manager, you'll be greeted with this window:  
![Screenshot of mod manager](https://i.imgur.com/Qid7S2u.png)

You might want to import mods you've already installed.  
You can do this by clicking on "File → Import installed mods":  
![Screenshot "File -> Import installed mods"](https://i.imgur.com/KDJtt9m.png)  

Ready to mod the game now? Good! Let's continue:

## 2. Import a mod
To import a mod, you can simply drag-and-drop a \*.ba2 file, an archive (\*.zip, \*.rar, \*.7z), or a folder into the mod order.  
Alternatively, you can click on the ![add-archive-3-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/add-archive-3-24.png) "Add archive" or ![add-folder-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/add-folder-24.png) "Add folder" buttons in the left panel.  
After importing a mod, the mod manager trys to auto-detect the correct installation options. You might need to set these options yourself, though.

Once imported, when you click on a mod in the list, it will open the side panel:  
![Screenshot of side panel](https://i.imgur.com/wfilRpl.png)  
From here, you can configure the mod.

## 3. Configure a mod
### Mod types
There are generally three different types of mods:

* **.ba2 archives**: These files contain textures, meshes, sound effects, interface files, and so on. You can think of them like \*.rar or \*.zip files.
* **.dll files**: These files get loaded by the game and contain instructions *(= machine code)*. They basically extend / change the game's functionality.
* **Loose assets**, such as files in a Strings folder.

The mod manager gives you four options on how to install a mod:

* **Bundle into \*.ba2 archives with other mods**: This will bundle mods into a `Bundled.ba2`, `Bundled - Textures.ba2`, or `Bundled - Sounds.ba2`. The files will get sorted for you.
* **Create separate \*.ba2 archive**: This will create a new \*.ba2 archive on every deployment.
* **Create separate \*.ba2 archive (Frozen)**: This will create a \*.ba2 archive once *(it will be stored in a folder: "FrozenData")* and then it will just copy and rename that archive into the Data folder. Freezing archives saves time on deployment, which is especially useful for huge re-texture mods (>1 GiB).
*  **Copy loose files**: This will copy files directly into a specified folder without putting them into a *.ba2 archive.

> ℹ️ To know how to install a particular mod, you'll need to read the installation instructions of the mod authors carefully.

Let's look at these options in more detail:

### Installation option: Bundled
![Install as: "Bundle into *.ba2 archives with other mods"](https://i.imgur.com/k7Ume0U.png)  
If you select the this option, the mod will get bundled in `Bundled.ba2`, `Bundled - Textures.ba2`, or `Bundled - Sounds.ba2` files.  
This option always works *(at least for mods that come as \*.ba2 files)*, but the deployment will take longer, as it rebuilds the bundled archives every time.

### Installation option: Separate archive
If you decide to select this option, you'll get a few additional options:  
![Install as: "Create separate *.ba2 archive"](https://i.imgur.com/U9YeJYx.png)

Here, you can give the archive a name:  
![https://i.imgur.com/AUdVp4f.png](https://i.imgur.com/AUdVp4f.png)

Also, you can select a preset. Since it is a mod that changes the **materials** of certain items _(it contains *.bgsm files)_,  
you could select the preset "General / Interface / Materials / Animations" or just leave it on "Auto-detect":\
![https://i.imgur.com/NYkhTRB.png](https://i.imgur.com/NYkhTRB.png)

You might want to check the "Freeze" checkbox as well.  
As said, it'll then pack the archive only once. This will therefore make the deployment process quicker.

### Installation option: Loose files
By the way, if you wonder about the "Copy loose files" option:  
![https://i.imgur.com/AkfMm9Y.png](https://i.imgur.com/AkfMm9Y.png)

It only gives you the option to select the installation path relative to the game's directory. _("." being the Fallout76 folder)_  
So, nothing too fancy.

### Auto-detect installation options
You can click "Attempt auto-detect installation options".  
The tool will look at the mod files and try to find the best options for it.  
This isn't magic though and it might set wrong options.

### Warnings
The tool will try to detect if a mod hasn't been installed or setup correctly and display a warning in the side panel.  
However, it doesn't pick up on everything that could go wrong, so you have to make sure, you read the mod author's instructions carefully.

Here's an example of how the warning might look like:  
![Warning](https://i.imgur.com/1Y2LN26.png)  
or:  
![Hint](https://i.imgur.com/0tf4A4s.png)

## 4. Deploy mods
The final step is to deploy mods.  
Click on "Deploy", and the mod manager then starts to go through the list, from top-to-bottom, to install every mod you enabled.  
It will also write all file names into Fallout76Custom.ini's "sResourceIndexFileList". (See also [Editing the resource list](#editing-the-resource-list))

# How-Tos

## How to get the pretty thumbnails in the side panel?
Example:  
![Pretty thumbnail in side panel](https://i.imgur.com/zVVPriH.png)

1. You have to be logged in to NexusMods. See [NexusMods Integration](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/NexusMods-Integration)
2. Copy and paste the link of each mod into the "Webpage (URL)" textbox of the side panel  
   _(otherwise the tool doesn't know what to do with it)_  
   !["Webpage (URL)" textbox](https://i.imgur.com/VF2rFQy.png)
4. Click on "Tools → Update mod information"  
!["Tools → Update mod information"](https://i.imgur.com/MupTPBY.png)

## How to check for updates?
Same as [above](#how-to-get-the-pretty-thumbnails-in-the-side-panel), but you click on "Tools → Check for updates".  
(though "Tools → Update mod information" also works)

As of now, you have to do so manually. It will not automatically check for updates.

## How to update a mod?
When an update is available *(and you use the NexusMods API)*, the title of the mod becomes pink:  
![Update available for SFE](https://i.imgur.com/Kv9MRML.png)

Or if you use the "Compact" layout, the version becomes bold and pink:  
![Version: 0.0.64 (0.0.65)](https://i.imgur.com/obtOMAS.png)


There is no "auto-update" for mods. I suggest to update a mod this way:
1. First, download the latest version of the mod from the Nexus.
2. Then delete all folder contents. There's a button you can click *(see image below)*.
3. Drag-and-drop the archive, folder, or \*.ba2 file into the little box *(see image below)*.
4. Check, if everything got imported correctly.
5. Click on "Set latest version" *(if you're using the NexusMods API)*.
6. Deploy.

![https://i.imgur.com/UfXUmvw.png](https://i.imgur.com/UfXUmvw.png)

## How to change where mods are stored?

You can pick where to store mods in the [profile options](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Game-Profiles).  
![](https://i.imgur.com/At9dTDM.png)

If you already have mods installed, you'll have to move the folders to the new location.  
By default, it stores mods in the game installation path.

For instance, let's say you set the profile up like so:  
Game path: `C:\Program Files (x86)\Steam\steamapps\common\Fallout76`  
Mods path: `D:\Mods\Fallout 76`

Then, you'll have to move the "Mods" and "FrozenData" folder into that new path:  
`D:\Mods\Fallout 76\Mods`  
`D:\Mods\Fallout 76\FrozenData`

# More information

## Keyboard shortcuts
| Action                         |                                                                                                                                            Button                                                                                                                                             | Shortcut                                             |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | ---------------------------------------------------- |
| Save changes                   |                                                                                                                                      File > Save changes                                                                                                                                      | Ctrl+S                                               |
| Select all mods                |                                                                                                                                              N/A                                                                                                                                              | Ctrl+A                                               |
| Deselect all mods              |                                                                                                                                              N/A                                                                                                                                              | Ctrl+D                                               |
| Selecting multiple mods        |                                                                                                                                              N/A                                                                                                                                              | Ctrl+Click or Shift+Click                            |
| Enable/disable all mods        |                                                                   ![Blue checkbox button](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/checked-checkbox-24(1).png)                                                                   | Spacebar                                             |
| Delete selected mods           |                                                                         ![Red trash bin button](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/delete-24.png)                                                                          | Delete or Backspace                                  |
| Move selected mods up and down | ![Teal arrow up button](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/arrow-up.png) and ![Teal arrow up button](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/arrow-down.png) | Drag and drop or <br>Ctrl+ArrowUp and Ctrl+ArrowDown |

## Side panel
If you wonder what the buttons in the panel do:
|                                                                             Button                                                                              | Action                                             |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------- |
|       ![add-archive-3-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/add-archive-3-24.png)       | Add any archive (*.zip, *.rar, *.7z, *.tar, *.ba2) |
|          ![add-folder-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/add-folder-24.png)          | Add a folder                                       |
| ![checked-checkbox-24(1).png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/checked-checkbox-24(1).png) | Check / uncheck selected or all mods               |
|               ![arrow-up.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/arrow-up.png)               | Move selected mod(s) up                            |
|             ![arrow-down.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/arrow-down.png)             | Move selected mod(s) down                          |
|            ![folder-3-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/folder-3-24.png)            | Open the folder the mod resides in                 |
|        ![snowflake-16-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/snowflake-16-24.png)        | Freeze selected mod(s)                             |
|                ![thaw-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/thaw-24.png)                | Unfreeze selected mod(s)                           |
|              ![delete-24.png](https://raw.githubusercontent.com/FelisDiligens/Fallout76-QuickConfiguration/master/Fo76ini/Resources/delete-24.png)              | Delete selected mod(s)                             |

_Tip: You can select multiple mods and perform actions in bulk. (Use Shift+Click or Ctrl+Click to select multiple mods)_

## Settings
### Mod list styles
You can choose between a "Standard" and a "Compact" layout in the settings:  
![Interface settings](https://i.imgur.com/Mqe2lWm.png)

Try them out and see which one you like more.

### Choosing a resource list
You can pick whether the mod manager uses sResourceIndexFileList or sResourceArchive2List.  
As far as I know, it makes no difference. Defaults to sResourceIndexFileList.

![](https://i.imgur.com/JEvy5GI.png)

### Editing the resource list
You cannot change the sResourceIndexFileList/sResourceArchive2List in the \*.ini file itself, because it will get overwritten by the mod manager.  
Instead, you may change it from the settings tab of the mod manager:  
![https://i.imgur.com/vshnspy.png](https://i.imgur.com/vshnspy.png)

* ⚠️ **Important:** The list entries are separated by new-lines, not commas! (This is to make it more readable)
* "Clean list" will remove non-existing files.
* "Reset" will reset the list, if you made an accident.
* Don't forget to hit "Apply changes".