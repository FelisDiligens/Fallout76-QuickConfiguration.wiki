Generally, I think there are two good ways of setting it up: Either [as a "Non-Steam Game" through Proton](https://www.reddit.com/r/linux_gaming/comments/pvzn03/running_nonsteam_games_using_proton/) or with [Bottles](https://flathub.org/apps/details/com.usebottles.bottles).

For the purpose of this guide, I'll install the mod manager in Bottles.

<!--
> ℹ️ **Note:** Some knowledge of how to use the terminal is recommended for this guide.
-->

## Step 1: Installing Bottles

1. Bottles is distributed as a flatpak. As such, please make sure to setup flatpak on your system: https://flatpak.org/setup/  
   *(If you're using Steam OS, it should be preinstalled)*
2. Next, install [Bottles](https://flathub.org/apps/details/com.usebottles.bottles). The easiest way is through the terminal: `$ flatpak install com.usebottles.bottles`  
   *(If you're asked to confirm something, read what changes and if you're okay with it, type 'y' and press Enter)*

<img src="https://i.imgur.com/xMWmJwY.png" width="500">

## Step 2: Add and configure a bottle

![](https://i.imgur.com/V6jqn9A.png)  
By now, Bottles should show up in your app grid, or starter. If not, you can start it through the terminal: `$ flatpak run com.usebottles.bottles`

I recommend to start it through the terminal, so you can see the output.

### Step 2.1: Create a new bottle

1. Start Bottles and let it finish the first time setup.
2. Switch to the `Bottles` tab and click on `Create a new Bottle...`.
3. Enter a name for the new bottle (e.g. "Apps") and select `Application`. After clicking on `Create`, let it finish the setup.

![](https://i.imgur.com/xWU1SSe.png)

### Step 2.2: Configure the bottle

1. Open the bottle details:  
   ![](https://i.imgur.com/EaGVdQO.png)
2. Click on "Dependencies":  
   ![](https://i.imgur.com/UWLCavz.png)
3. Install Mono:  
   ![](https://i.imgur.com/CNihBqh.png)
4. Install Gecko:  
   ![grafik](https://user-images.githubusercontent.com/47528453/228777461-fdf2fa95-6bb3-44ef-8c1e-ed71c5c89eb4.png)

<!--
3. Install .NET Framework 4.8:  
   ![](https://i.imgur.com/zrKqsFo.png)
-->

It will appear as though it is freezing and might show errors, if you started it from the terminal. Grab a coffee and let it finish.

<!--
![](https://i.imgur.com/v7eERxj.png)

It should look like this after it's done:  
![](https://i.imgur.com/8o8OiCG.png)

If it takes longer than 10-15 minutes or if .NET Framework 4.8 fails to install, you could try to kill the Bottles process, delete the bottle and try again from Step 2.1. But this time, try to install "mono (Wine mono)" instead. It should also finish significantly faster.
-->

## Step 3: Install the mod manager

1. Download the latest version of the mod manager (Setup *.exe): [Download page](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/releases/latest)
2. On the "Details" page, click on "Run Executable..."  
   ![](https://i.imgur.com/bVqRzJp.png)
3. Confirm the Sandbox warning.
4. Select the `Setup_v1.x.x.exe` file that you downloaded previously.
5. Follow the setup process as you would on Windows.

<img src="https://i.imgur.com/NfDCWQC.png"><br>
<img src="https://i.imgur.com/PaTwOhY.png" width="250">
<img src="https://i.imgur.com/mrgQaA3.png" width="250">
<img src="https://i.imgur.com/gYHAyUt.png" width="250">

After the installer has finished, "Fo76ini" should appear in the Programs menu. From there, you can add it to your library or create a shortcut:  
![](https://i.imgur.com/RUQeFRk.png)

## Step 4: Starting and configuring the mod manager

As you start the app, you'll be greeted with the usual first start popup:  
![](https://i.imgur.com/toL1Qa2.png)

Also, the app looks ugly as hell, but that's just cosmetics...

1. Choose Steam as your "Game Edition".
2. The path can be a bit tricky. Enter something like this: `Z:\home\<username>\.local\share\Steam\steamapps\common\Fallout 76\`
3. Click `OK`
4. Next, click on the profile in the bottom left corner:  
   ![](https://i.imgur.com/mIRuLXQ.png)
5. Then click `Edit profile`:  
   ![](https://i.imgur.com/18wnbd6.png)
6. Check the advanced options:  
   ![](https://i.imgur.com/lnkIUCL.png)
7. Enter the path to your \*.ini files. You have to enter something like this:  
   - `Z:\home\<username>\.local\share\Steam\steamapps\compatdata\1151340\pfx\c_drive\Users\steamuser\Documents\My Games\Fallout 76\`  
   - `Z:\home\<username>\.steam\steam\steamapps\compatdata\1151340\pfx\drive_c\users\steamuser\Documents\My Games\Fallout 76\`  
  ![](https://i.imgur.com/cwQu3BV.png)  
  (Alternatively, if this should fail, you can make a symlink to the `My Games\Fallout 76` folder and point to the symlink.
8. Click the link above to save the profile:  
  ![](https://i.imgur.com/jCKzT5r.png)

## Troubleshooting

### I can't access the game path from the app.

If you installed Bottles with Flatpak, you may need to grant Bottles permissions to access your file system.  
The easiest way to do this is using [Flatseal](https://flathub.org/apps/details/com.github.tchx84.Flatseal).  

Close the app and bottles.  
Then in Flatseal, select com.usebottles.bottles, scroll down to the filesystem section, and allow "filesystem=host" and "filesystem=home".  
After starting bottles and the app again, it should show up.

![image](https://user-images.githubusercontent.com/47528453/224678992-5588ffbc-cf34-4ca3-9740-0cff45cf4e8a.png)

### "What's new" and "Tweaks → Info" don't load

If the page is blank, you might have forgotten to install "Wine Gecko" or installed a mismatched version of it.  
Make sure to install the correct version of both the 32 bit and 64 bit MSIs according to this page: https://wiki.winehq.org/Gecko

## Closing thoughts

If you followed the guide closely, you should now be able to configure Fallout 76 and install mods. However, the tool might be broken here or there. It might also run slower and the UI elements might take a while to load in.

<!--
For example, the "Play" button won't work.

It won't display the "What's new" message or the "Info" message under the Tweaks tab. For that, you could set the Bottle's Windows version to "Windows 7".

As for the "uglyness", I tried to change the Wine visual style to "Light" or "Windows 10". Both times, it just crashes with the following error message:
```
System.ArgumentException: Given combination of Class, Part, and State is not defined by the current visual style.
```
![](https://i.imgur.com/KXGQiyc.png)

Apropos crashes... It might crash when clicking some buttons, such as ![](https://i.imgur.com/9JLTeth.png).

-->

But it works for the most part.

For quick access, you can rename it and add it to the library:  
![](https://i.imgur.com/HhWGbR1.png)

Or you could create a desktop shortcut.

That's it from me.

Happy hunting,  
~ FelisDiligens