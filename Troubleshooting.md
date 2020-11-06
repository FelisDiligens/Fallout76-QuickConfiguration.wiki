## Tool crashes on startup
### Couldn't parse *.ini files - What to do?
See: [Troubleshooting: *.ini files](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Troubleshooting:-*.ini-files)

### Issues with OneDrive
`System.IO.IOException: The cloud file provider is not running.`  
If you're syncing your Documents folder with OneDrive, make sure that OneDrive is running and sync is on.

<details>
<summary>You can also disable the back up feature... (click to see how)</summary>

You can also disable the back up feature by going into OneDrive's settings → Back up → Manage back up  
![Screenshot](https://cdn.discordapp.com/attachments/898832501961805845/1000310328183242783/unknown.png)

then unselect all three folders:  
![Screenshot](https://cdn.discordapp.com/attachments/898832501961805845/1000310429937041488/unknown.png)
</details>

If you don't want to disable it, go to your `OneDrive\Documents\My Games` folder, right-click the `Fallout 76` folder, and click "Always keep on this device".  
(You probably need to navigate to the folder starting from the OneDrive folder to have this option available.)

## Issues with DPI scaling
See: [Troubleshooting: DPI Scaling issues](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Troubleshooting:-DPI-Scaling-issues)

## Issues with the mod manager
### I cannot drag-and-drop files into the mod manager.
If you're running the mod manager with administrator privileges, Windows will block drag-and-drop for security reasons. (Read more in [this blog post](https://web.archive.org/web/20110220151412/http://blogs.msdn.com/b/patricka/archive/2010/01/28/q-why-doesn-t-drag-and-drop-work-when-my-application-is-running-elevated-a-mandatory-integrity-control-and-uipi.aspx))

If possible, try running the mod manager without admin rights. If you can't, because the tool will otherwise crash, use the import buttons/links. They should always work.

### The mod manager crashes with "System.UnauthorizedAccessException" when I try to install mods.
I noticed that for some Xbox Game Pass users, the tool just crashes when it tries to write to the game folder.  
Running the tool as admin should normally fix this. But this comes with some caveats. (See [I cannot drag-and-drop files into the mod manager](#i-cannot-drag-and-drop-files-into-the-mod-manager))

### I can't run Archive2.exe / *.ba2 files are missing
Look into "archive2.log.txt".
If you can spot "System.IO.FileNotFoundException: Could not load file or assembly 'Archive2Interop.dll'",
then [Visual C++ Redistributable for Visual Studio 2012 Update 4](https://www.microsoft.com/en-us/download/details.aspx?id=30679) is missing. Download and install it.

I've found the solution here, btw: https://www.nexusmods.com/fallout4/mods/28795/?tab=posts

EDIT: From version 1.8 onward, the tool will display an error message, saying "Archive2 failed to pack/extract archive".

## Login with NexusMods failed
See: [Troubleshooting: Login with NexusMods failed](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/wiki/Troubleshooting:-Login-with-NexusMods-failed)