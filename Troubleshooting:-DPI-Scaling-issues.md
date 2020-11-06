High-DPI scaling might break the user interface of the tool.  
It may also cause weird behavior, like drag&drop in the mod manager not working properly.

This is because the tool currently doesn't handle scaling properly.

### Examples:
<a href="https://i.imgur.com/YtuQvGp.png"><img src="https://i.imgur.com/YtuQvGp.png" height="200"></a>
<a href="https://i.imgur.com/Mut671F.png"><img src="https://i.imgur.com/Mut671F.png" height="200"></a>
<a href="https://i.imgur.com/DAPKl0i.png"><img src="https://i.imgur.com/DAPKl0i.png" height="200"></a>
<a href="https://i.ibb.co/3Rg4m7Q/Screenshot-2022-06-23-020913.png"><img src="https://i.imgur.com/bq7Nu13.png"></a>

<!--
### Warning message:
I added a warning message to indicate that:

![](https://i.imgur.com/U5Yfyql.png)
-->

## How to fix scaling issues?
### Under Windows 10 (and newer):
![](https://i.imgur.com/ZAjlK2S.png) ![](https://i.imgur.com/C1f6mNF.png)

1. Go to the app directory
2. Right-click on "Fo76ini.exe" and click "Properties"
3. Open the "Compatibility" tab
4. Click "Change high DPI settings"
5. Tick "Override high DPI scaling behavior. Scaling performed by:"
6. Select "System" or "System (Enhanced)"
7. Click "OK" and then "OK".
8. Restart the tool.

This way, Windows will use Bitmap scaling and the tool should function correctly.  
However, the tool might appear blurry or partly blurry this way.