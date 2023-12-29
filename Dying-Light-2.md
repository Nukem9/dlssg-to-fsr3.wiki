Getting the mod to work is a bit tedious but doable, it will take about 5 minutes, all steps are listed below:

1.  [Download DLSS Tweaks](https://github.com/emoose/DLSSTweaks/releases) and follow the instructions to install it in the game .exe directory ("...\Dying Light 2\ph\work\bin\x64")

2. Move Nukem9's mod files ([DLSSTweaks version](https://www.nexusmods.com/site/mods/738?tab=files&file_id=2591)) in the game .exe directory with DLSS Tweaks.

3. Follow the the [READ ME (DLSSTweaks).txt](https://github.com/Nukem9/dlssg-to-fsr3/blob/master/resources/READ%20ME%20(DLSSTweaks).txt) instruction

4. Download this modified [version.dll](https://gofile.io/d/x9BzNY) file and move it into the game .exe directory (Thanks to original repository [DLSSSpoofer](https://github.com/nitrog0d/DLSSSpoofer))

4,5. Windows will most likely detect the file as a threat, in order to download it or use it you need to [disable Real-Time Protection from Windows Defender](https://support.microsoft.com/en-us/windows/turn-off-defender-antivirus-protection-in-windows-security-99e6004f-c54c-8509-773c-a4d776b77960). If you don't trust the file, you can execute an Anti-Virus scan with 3rd parties softwares such as Malwarebytes

5. Launch the game, in the video options you should have the frame generation option, turn it on, it might crash on first try but then it should be fine and also required driver update min 546.33.

[Video Tutorial](https://streamable.com/btg0lg)

Sometimes users experience frame duplication instead of frame generation, not clear why yet.

if you experience constant crashes, try manually adding dll path override for nvngx_dlssg->dlssg wrapper in dlss tweaks

[Return to Game List](https://github.com/Nukem9/dlssg-to-fsr3/wiki/Game-Compatibility-List)