The game doesn't recognize the main loader (a 186KB file), and after enabling the DLSS G option, the game disables it again.

This issue was resolved by integrating the dlss-to-fsr3 mod into Optiscaler. Now the loader is included within it and functions more properly (you still need **dlssg_to_fsr3_amd_is_better.dll** file).

To enable dlss-to-fsr3 in the game, you need to install [Optiscaler 0.7.7](https://github.com/cdozdil/OptiScaler/releases/tag/nightly) and activate the DLSS-G mode in Optiscaler or via the optiscaler.ini file:

`[FrameGen]`

`FGType = nukems`

After this, you can enable frame generation in the game's settings.

![image](https://github.com/user-attachments/assets/3bce4ea7-f87b-436b-a17f-09b4cdd9b5df)
![image](https://github.com/user-attachments/assets/2c846f22-ff02-497a-bb74-dbeb51714820)



